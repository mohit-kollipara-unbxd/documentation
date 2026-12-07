# Mimir panic alert fixes (monitor 133958299)

- Repo: mimir
- Branch: dynamic_fields_errors
- Date: 2026-12-01

Week of 2026-11-24 to 2026-11-30: rb 3,267 panics (3,260 on ruleset image_search), qb 94, docstore 65, ~30 each on groot, search, qcs, assets, dim_ner, analysis, ner, reranker.recommend.

## 1. Image search error response missing Header map and SearchMetaData

File: `internal/network/node/search/search.go:171`

Before:
```go
res = &resp.Response{
	StatusCode: http.StatusOK,
	Status:     "OK",
	SearchResponse: &resp.SearchResponse{
		Response: &resp.ProductResponse{
			NumberOfProducts: 0,
			Start:            0,
			Products:         []interface{}{},
		},
	},
}
```

After:
```go
res = resp.GetResponse(req)
res.StatusCode = http.StatusOK
res.Status = "OK"
res.SearchResponse = &resp.SearchResponse{
	SearchMetaData: &resp.SearchMetaData{},
	Response: &resp.ProductResponse{
		NumberOfProducts: 0,
		Start:            0,
		Products:         []interface{}{},
	},
}
```

What it does: Builds the image-error placeholder response through `GetResponse`, so `Header` is initialised, and gives it an empty `SearchMetaData`.
Why: rb `BuildHeaders` -> `addRespHeaders` wrote the no-cache header into a nil `Header` map ("assignment to entry in nil map"). Every image search with a reranker image error (too small, too big, ...) panicked in rb. Datadog: rb image_search panics per sitekey matched `node.image_search.solr_skipped.count` one-to-one. The missing `SearchMetaData` also made `buildImageMetadata` return early, so the 4101-4105 image error codes never reached the client.
Complexity: O(1).

## 2. condNode sent false-branch skip to the true port

File: `internal/network/graph.go:40`

Before:
```go
if cn.falseRecv {
	cn.Out[0] <- node.NextNodeCtx(
```

After:
```go
if cn.falseRecv {
	cn.Out[1] <- node.NextNodeCtx(
```

What it does: When the input has `SkipNext`, the false receiver now gets its skip context on its own port.
Why: The true branch got two messages and the false branch none. goflow closes a process's outputs when it returns, so the false-branch node read nil, panicked, failed to emit, and the nil cascaded so every node on that branch panicked once per request (groot, docstore, qb, search, qcs, assets, ner, dim_ner, analysis, reranker.recommend, all with no sitekey tag).
Complexity: O(1).
