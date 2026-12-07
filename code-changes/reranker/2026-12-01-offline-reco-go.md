# Offline reco ported to goreranker

- Repo: reranker
- Branch: offline_reco_go (stacked on v2_bugs_p0 / PR #619)
- Date: 2026-12-01

## 1. Olympus client: ctx, status check, body close, metadata

File: `internal/downstreams/olympus/olympus_svc.go`, `internal/downstreams/olympus/models.go`

Before:
```go
req, err := nethttp.NewRequest(nethttp.MethodPost, url, &buf)
...
err = json.NewDecoder(res.Body).Decode(&resBody)
```
```go
Data struct {
	Features interface{} `json:"features,omitempty"`
}
```

After:
```go
req, err := nethttp.NewRequestWithContext(ctx, nethttp.MethodPost, url, &buf)
...
defer res.Body.Close()

if res.StatusCode < 200 || res.StatusCode > 299 {
	logger.Error("olympus returned non-2xx status", log.Int("status", res.StatusCode))
	return nil, fmt.Errorf("olympus returned status %d", res.StatusCode)
}
```
```go
Data struct {
	Features interface{}    `json:"features,omitempty"`
	Metadata map[string]any `json:"metadata,omitempty"`
}
```

What it does: calls now honour the caller's timeout, error responses become errors, the response body is always closed, and `metadata.PRP_MAX` can be read.
Why:
- A ctx timeout was never applied.
- A 4xx/5xx body was decoded as an empty success.
- The body was never closed, which leaks connections.
Complexity: O(1)

## 2. Offline reco config, flag and request/response fields

Files: `internal/downstreams/configstore/configstore.go`, `cmd/reranker/flags/flag.go`, `internal/recommend/models/model.go`

After:
```go
OfflineRecoFilter   []string `mapstructure:"offline_reco.filter"`
OfflineRecoBoost    []string `mapstructure:"offline_reco.boost"`
OfflineRecoNorm     *float64 `mapstructure:"offline_reco.boost.norm"`
OfflineRecoFNorm    *float64 `mapstructure:"offline_reco.filter.norm"`
OfflineRecoType     string   `mapstructure:"offline_reco.boost.type"`
OfflineRecoAdditive []string `mapstructure:"offline_reco.merchandising_rules.additive"`
OfflineRecoMulti    []string `mapstructure:"offline_reco.merchandising_rules.multiplicative"`
```
```go
OfflineRecoTimeout int // OFFLINE_RECO_TIMEOUT, default 700 ms
```
```go
OfflineReco *FlexBool `json:"offline_reco,omitempty"`
OfflineRecoMode *string `json:"offline_reco.mode,omitempty"`
OfflineRecoFilter FlexStrings `json:"offline_reco.filter,omitempty"`
...
BoostedProducts []map[string]any `json:"boosted_products,omitempty"`
```

What it does:
- Reads every offline reco key from the deployment and the request.
- Lenient JSON types accept `true` or `"true"`, `40` or `"40"`, and a list or a single string.
- `boosted_products` is added to the response and debug.

Why: Go only had `offline_reco` and `offline_reco.mode`, and never used them.
Complexity: O(1)

## 3. New package `internal/recommend/offlinereco`

Files: `offlinereco.go`, `rules.go`, `merge.go`

`offlinereco.go`:
- `Resolve(req, md, v2)` builds the config with Python's rules:
  - v2 takes body values only, with mode `boosted_products` and norm 40 by default;
  - v1 takes the query param, else the deployment, with mode `patch` and filter/boost norm 100/200 by default;
  - `negative` type gives `1/norm` (0.01 when the norm is 0).
- `Get(...)` makes one Olympus `_batch` call with Python's exact payload, under a 700 ms ctx timeout. It dedupes rows by `uniqueId` and marks boosted ids with a hash set. It reads only the columns the rules use, then applies the rules. It records the `downstream:olympus_recommender` latency.

`rules.go`:
- Uses the same regexes as Python, so the same rules are accepted.
- `SOQ-SQ` → `TM` only when TM has a value; `PRP` = `PRP_MAX - PRP`.
- Expressions (`+ - * /`, unary, parentheses) are parsed **once** into closures, then evaluated per row.
- Validation is all-or-nothing. Each boost: NaN → 0, <0 or >10000 → 0, and a NaN true-boost falls back to the false-boost.
- `score = Σadditive × (Σmultiplicative or 1)`.

`merge.go`:
- `Patch` joins offline scores onto the platform rows with a hash map (`score += offline`, `original_score = max(orig or 0, offline or 0)`), appends offline-only rows with other columns null, stable-sorts by score, and keeps the first `count` distinct `uniqueId`s.
- `Boosted` returns rows in Olympus order.

Why: port Python's `offline_recommender_v2` and the merchandising rules, which handle 69M calls a month.
Complexity:
- Fetch: O(n + m).
- Rules: O(R·N), with no per-row parsing or eval.
- Patch: O(N + M + K log K).

## 4. Recommend service and handler wiring

Files: `internal/recommend/service.go`, `internal/recommend/handler.go`

After:
```go
oc := offlinereco.Resolve(req, deployment.ModelMetadata, req.Version == v2API)
var offlineCh chan []offlinereco.Row
if oc.Active() && req.Platform != c.PLATFORM_CTL {
	offlineCh = make(chan []offlinereco.Row, 1)
	go func() {
		offlineCh <- offlinereco.Get(ctx, s.olympus, s.downstreamHist, logger, req.SiteKey, req.UserId, oc)
	}()
}
...
recsRes, err := strategy.Recommend(ctx, rd)
if err != nil {
	if offlineCh == nil {
		return nil, nil, err
	}
	logger.Error("platform failed, serving offline recommendations", log.Error(err))
	s.errCounter.With("sitekey", req.SiteKey, "api", req.Version, "platform", req.Platform).Add(1)
	recsRes = &models.RecoResponse{Df: offlinereco.EmptyFrame()}
}
...
if offlineCh != nil {
	rows := <-offlineCh
	if oc.Mode == offlinereco.ModePatch {
		recsRes.Df = offlinereco.Patch(recsRes.Df, rows, req.Count)
	} else {
		boosted = offlinereco.Boosted(rows)
	}
}
```

What it does:
- The Olympus call runs at the same time as the platform call.
- If the platform fails, offline recs are served instead, as in Python.
- `patch` or `boosted_products` is applied after score normalisation.
- The v1 decoder reads the `offline_reco*` query params, with repeated params as lists.

Why: wire the feature in without touching requests that don't enable offline reco.
Complexity: latency becomes max(platform, Olympus) instead of the sum, saving about 55 ms p95.

## Verification

- 20 fixture cases were run through Python master's real `Recommender.recommend` (heavy imports stubbed, fake Olympus and platform) and through the Go package (a temporary harness, deleted afterwards). **0 diffs** in products, scores, `original_score`, `boosted_products` or the Olympus payload.
  - Cases: patch, boosted, filter+boost, norm, negative type, additive, TM, null TM, multiplicative-only, both rule types, out-of-range, invalid rule, missing field, non-numeric field, `/` and expression boosts, NaN true-boost, count truncation, platform error, Olympus error, malformed response.
- `go build ./...`, `go vet` on the touched packages: clean.
- `go test ./...`: only the 4 pre-existing failures remain.

## Python bugs reproduced on purpose (ranking unchanged), for a product decision

1. `filter_norm` reads `offline_reco.boost.norm`, so the filter and boost norms are always equal. The v1 `filter_norm`/`boost_norm` params do nothing. Go adds an optional `offline_reco.filter.norm` key as the fix path.
2. Valid rules replace the base score, so boost membership and the norms stop mattering.
3. Multiplicative-only rules make every offline score 0.
4. Boosts outside 0–10000 become 0 rather than being clamped.
5. In patch mode, a negative or null platform `original_score` becomes 0.
6. One invalid rule disables all rules.

## Fixed in Go (output identical)

- Unknown mode no longer calls Olympus.
- Olympus runs concurrently with the platform.
- Duplicate Olympus ids are deduped.
- v1 debug puts `boosted_products` under `debug`.
- A string `"false"` for `offline_reco` no longer turns the feature on.

## 5. Review fix: weakly typed deployment decoding (2026-12-04)

File: `internal/downstreams/configstore/albus.go`

Before:
```go
if err = mapstructure.Decode(ci, &dep); err != nil {
```

After:
```go
if err = decodeDeployment(ci, &dep); err != nil {
...
func decodeDeployment(in any, out *Deployment) error {
	d, err := mapstructure.NewDecoder(&mapstructure.DecoderConfig{
		WeaklyTypedInput: true,
		Result:           out,
	})
	if err != nil {
		return err
	}
	return d.Decode(in)
}
```

What it does: a deployment value like `"40"` for a number, `"true"` for a bool, or a single string for a list now decodes instead of failing.
Why: the new `offline_reco.*` keys made `Deployment()` fail on mistyped configs, which would 500 every Go recommend call for that site even with offline reco off. Python passes these values through without casting.
Complexity: O(size of config), same as before

## 6. Review fix: `count <= 0` guard in Patch

File: `internal/recommend/offlinereco/merge.go`

After:
```go
if count <= 0 {
	count = total
}
```

What it does: a zero or negative count keeps every row instead of returning nothing.
Why: a cheap guard for a case that's unreachable today, since both decoders default count to 25.
Complexity: O(1)
