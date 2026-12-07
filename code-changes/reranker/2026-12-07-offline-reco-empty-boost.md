# Python offline reco: keep products when the boost list is empty

- Repo: reranker
- Branch: optimsations_logs (PR unbxd/reranker#591)
- Date: 2026-12-07

## 1. Empty boost list no longer drops offline recs

File: `app/ltr/offline_recommender_v2.py`

Before:
```python
filter_products = olympus_batch_resp['data']['features']['filter_request']
filtered_df = pd.DataFrame(filter_products).set_index('uniqueId')
...
if 'boost_request' in olympus_batch_resp['data']['features']:
    try:
        boost_products = olympus_batch_resp['data']['features']['boost_request']
        boost_df = pd.DataFrame(boost_products).set_index('uniqueId')
        filtered_df['score'] += filtered_df.index.isin(boost_df.index) * boost_norm
    except Exception as e:
        self._log_olympus_error(sitekey, uid, 'boost_request', str(e))
        return pd.DataFrame()
```

After:
```python
features = olympus_batch_resp['data']['features']
filter_products = features['filter_request'] or []
if not filter_products:
    return pd.DataFrame()
...
boost_products = features.get('boost_request') or []
if boost_products:
    try:
        boost_ids = {p.get('uniqueId') for p in boost_products if isinstance(p, dict)}
        filtered_df['score'] += filtered_df.index.isin(boost_ids) * boost_norm
    except Exception as e:
        self._log_olympus_error(sitekey, uid, 'boost_request', str(e))
```

What it does:
- An empty or malformed boost list now only skips the boost, and the filtered products are kept.
- An empty filter list returns early without an error log.

Why: `pd.DataFrame([]).set_index('uniqueId')` raises `KeyError`, so a normal "no boost matches" response dropped every offline rec for the user and logged an error.
Complexity: boost lookup is now an O(m) set build plus an O(n) `isin`, with no second DataFrame.

Verified: old vs new run on 8 Olympus responses.
- Normal and no-boost responses give identical output.
- An empty boost list, and boost rows without `uniqueId`, now keep the filtered products.
- An empty filter list, malformed responses and Olympus errors are unchanged.
