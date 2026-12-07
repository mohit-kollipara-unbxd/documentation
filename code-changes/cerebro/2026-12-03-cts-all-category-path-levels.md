# Category top sellers: keys for every categoryPath level

- Repo: cerebro
- Branch: top_sellers_issue
- Date: 2026-12-03

## 1. Remove the 4-level cap on category path keys

File: `components/transform/top_sellers/src/top_sellers/utils.py:61`

Before:
```python
def get_cat_paths_from_category_path(cat_paths, separator, max_levels=4):
    ...
        for i in range(1, min(len(parts), max_levels) + 1):
```

After:
```python
def get_cat_paths_from_category_path(cat_paths, separator, max_levels=None):
    ...
        depth = len(parts) if max_levels is None else min(len(parts), max_levels)
        for i in range(1, depth + 1):
```

File: `components/transform/top_sellers/src/component.py:340`

Before:
```python
    cat_paths_from_category_path_udf = udf(
        lambda paths: utils.get_cat_paths_from_category_path(
            paths, separator=category_separator, max_levels=MAX_CAT_LEVELS_TO_PROCESS
        ),
        ArrayType(StringType())
    )
```

After:
```python
    cat_paths_from_category_path_udf = udf(
        lambda paths: utils.get_cat_paths_from_category_path(paths, separator=category_separator),
        ArrayType(StringType())
    )
```

What it does: Builds a path key for every level of every categoryPath value in the feed, so a product counts toward each of its category paths, including level 5 and deeper (e.g. `Groceries^_^Fresh Chilled^_^Fresh Vegetables^_^Onions Garlic^_^Onions`).
Why: Paths were cut at level 4, so deeper categoryPath entries never got a key and their products were never scored there.
Complexity: O(total path segments) per product, same as before; a `max_levels` cap can still be passed.
