# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.40 | 0.40 | 1.00 | 945 | 4214 | live |
| base-tool-few | tool | few | 0.60 | 0.60 | 1.00 | 1906 | 6444 | live |
| base-sql-few | sql | few | 0.27 | 0.20 | 0.60 | 471 | 1908 | live |
| adapted-tool-zero | tool | zero | 0.47 | 0.40 | 1.00 | 1033 | 6373 | live |
| adapted-sql-few | sql | few | 0.27 | 0.20 | 0.87 | 471 | 1916 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.6,
  "adapted": 0.4
 },
 "tokens_per_solved": {
  "base_best": 6444,
  "adapted": 6373
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.2,
  "delta": 0.0
 }
}
```
