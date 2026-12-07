# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16388 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1916 | 13581 | live |
| base-sql-few | sql | few | 0.29 | 0.12 | 0.70 | 471 | 1712 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.98 | 1.00 | 1056 | 3434 | live |
| adapted-sql-few | sql | few | 0.39 | 0.27 | 1.00 | 471 | 1293 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9833
 },
 "tokens_per_solved": {
  "base_best": 13581,
  "adapted": 3434
 },
 "regression": {
  "contract": "sql",
  "base": 0.1167,
  "adapted": 0.2667,
  "delta": 0.15
 }
}
```
