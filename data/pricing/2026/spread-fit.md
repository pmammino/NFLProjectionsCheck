# Is the projection's band too narrow? — 2026

93,162 live markets (every rung of every ladder) with a graded outcome, weeks 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16. Every projection is the one that capture actually had, rebuilt from git history.

## 1. Is the band too narrow?

The projection's own P(over) against how often the over happened, all rungs, all weeks. A band that is too narrow prices tails it should not: a 1% over that happens 4% of the time. `widened` applies the best single multiplier (descriptive, fitted on these same rows).

**yards** (passYds, rushYds, recYds) — best multiplier 1.60

| projection says | rungs | projection | widened | happened |
| --- | --- | --- | --- | --- |
| 0–3% | 7,960 | 0.9% | 5.7% | 9.3% |
| 3–10% | 6,650 | 6.2% | 16.7% | 12.9% |
| 10–25% | 9,064 | 17.1% | 27.4% | 21.2% |
| 25–50% | 12,870 | 37.9% | 42.3% | 36.7% |
| 50–75% | 17,116 | 62.4% | 57.9% | 54.7% |
| 75–90% | 7,740 | 82.0% | 71.8% | 73.1% |
| 90–100% | 1,861 | 93.5% | 83.2% | 83.3% |

**counts** (passAtt, completions, rushAtt, receptions) — best multiplier 1.30

| projection says | rungs | projection | widened | happened |
| --- | --- | --- | --- | --- |
| 0–3% | 2,705 | 1.1% | 3.5% | 8.2% |
| 3–10% | 3,488 | 6.3% | 11.8% | 10.0% |
| 10–25% | 5,243 | 17.1% | 23.1% | 18.0% |
| 25–50% | 7,268 | 38.0% | 40.6% | 37.4% |
| 50–75% | 7,130 | 61.8% | 59.2% | 58.7% |
| 75–90% | 3,229 | 82.0% | 76.1% | 79.4% |
| 90–100% | 838 | 93.6% | 88.3% | 82.5% |

"Happened" tends to sit a little above any price: the actuals feed omits players with an all-zero line, which tilts outcomes toward overs.

## 2. How wide, and is it stable?

Multiplier on the floor and ceiling distances from the median (1 = as projected), fitted by log-loss on every rung, pooled over a group's stats. **Used** is the number the walk-forward applies: marked down by one bootstrap standard error, capped at 1.6, and only if the log-loss gain clears a clustered z of 2 on at least 150 player-weeks.

| as of | group | rungs | player-weeks | best | ± se | used | why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| going into week 1 | yards | 0 | 0 | – | – | 1.00 | too-few-player-weeks |
| going into week 1 | counts | 0 | 0 | – | – | 1.00 | too-few-player-weeks |
| going into week 2 | yards | 247 | 169 | 2.50 | 0.12 | **1.60** | applied |
| going into week 2 | counts | 201 | 171 | 2.50 | 0.41 | 1.00 | not-solid |
| going into week 3 | yards | 401 | 183 | 2.50 | 0.13 | **1.60** | applied |
| going into week 3 | counts | 283 | 185 | 2.00 | 0.51 | 1.00 | not-solid |
| going into week 4 | yards | 708 | 211 | 1.80 | 0.37 | 1.00 | not-solid |
| going into week 4 | counts | 415 | 206 | 1.40 | 0.33 | 1.00 | not-solid |
| going into week 5 | yards | 1,403 | 261 | 2.50 | 0.27 | **1.60** | applied |
| going into week 5 | counts | 616 | 238 | 1.40 | 0.23 | 1.00 | not-solid |
| going into week 6 | yards | 7,833 | 459 | 1.80 | 0.15 | **1.60** | applied |
| going into week 6 | counts | 2,896 | 426 | 1.20 | 0.10 | 1.00 | not-solid |
| going into week 7 | yards | 13,950 | 651 | 1.60 | 0.10 | **1.50** | applied |
| going into week 7 | counts | 5,092 | 608 | 1.40 | 0.11 | **1.29** | applied |
| going into week 8 | yards | 19,870 | 844 | 1.60 | 0.09 | **1.51** | applied |
| going into week 8 | counts | 7,539 | 791 | 1.30 | 0.09 | **1.21** | applied |
| going into week 9 | yards | 24,189 | 1038 | 1.60 | 0.08 | **1.52** | applied |
| going into week 9 | counts | 9,544 | 974 | 1.30 | 0.06 | **1.24** | applied |
| going into week 10 | yards | 28,723 | 1241 | 1.60 | 0.08 | **1.52** | applied |
| going into week 10 | counts | 11,814 | 1167 | 1.30 | 0.07 | **1.23** | applied |
| going into week 11 | yards | 33,077 | 1439 | 1.60 | 0.07 | **1.53** | applied |
| going into week 11 | counts | 14,215 | 1358 | 1.30 | 0.07 | **1.23** | applied |
| going into week 12 | yards | 37,331 | 1626 | 1.60 | 0.06 | **1.54** | applied |
| going into week 12 | counts | 16,567 | 1534 | 1.30 | 0.06 | **1.24** | applied |
| going into week 13 | yards | 41,698 | 1859 | 1.60 | 0.07 | **1.53** | applied |
| going into week 13 | counts | 18,927 | 1762 | 1.30 | 0.05 | **1.25** | applied |
| going into week 14 | yards | 46,532 | 2058 | 1.60 | 0.06 | **1.54** | applied |
| going into week 14 | counts | 21,627 | 1954 | 1.30 | 0.05 | **1.25** | applied |
| going into week 15 | yards | 51,150 | 2276 | 1.60 | 0.06 | **1.54** | applied |
| going into week 15 | counts | 24,259 | 2161 | 1.30 | 0.05 | **1.25** | applied |
| going into week 16 | yards | 58,490 | 2510 | 1.60 | 0.06 | **1.54** | applied |
| going into week 16 | counts | 27,707 | 2387 | 1.30 | 0.05 | **1.25** | applied |

Each week on its own (best multiplier from that week's rows alone; – under 150 rows):

| group | wk 1 | wk 2 | wk 3 | wk 4 | wk 5 | wk 6 | wk 7 | wk 8 | wk 9 | wk 10 | wk 11 | wk 12 | wk 13 | wk 14 | wk 15 | wk 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| yards | 2.50 | 2.50 | 1.20 | 2.50 | 1.70 | 1.40 | 1.60 | 1.70 | 1.50 | 1.70 | 1.60 | 1.40 | 1.80 | 1.50 | 1.60 | 1.30 |
| counts | 2.50 | – | – | 1.30 | 1.20 | 1.70 | 1.10 | 1.50 | 1.10 | 1.50 | 1.50 | 1.20 | 1.30 | 1.20 | 1.30 | 1.30 |

It is above 1 everywhere it can be measured, but how far above moves with the week and the amount of ladder. That is why the used number is pooled, marked down and capped rather than the best fit.

## 3. Walk-forward: does it price the projection better?

Weeks 2, 3, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, each priced with the multiplier fitted on the weeks before it. Projection-alone Brier against what happened (lower is better); the difference is widened − as-projected, clustered by player-week, so negative is better.

|  | markets | player-weeks | as projected | widened | widened − projected | log-loss: projected → widened |
| --- | --- | --- | --- | --- | --- | --- |
| near the money | 48,327 | 2463 | 0.2470 | 0.2412 | -0.0058 (z -11.0) | 0.7034 → 0.6834 |
| long-shot overs (books 3–15%) | 20,351 | 2448 | 0.0791 | 0.0820 | +0.0029 (z 4.7) | 0.3387 → 0.3174 |
| all rungs | 91,818 | 2464 | 0.1865 | 0.1847 | -0.0018 (z -4.4) | 0.5751 → 0.5566 |

## 3b. Does the cap decide it?

The same walk-forward under other caps, so the choice of cap does not quietly decide the answer (Brier difference widened − projected, and the share near the money):

| cap | near the money: Brier | z | share near the money | all rungs: Brier | z |
| --- | --- | --- | --- | --- | --- |
| 1.2 | -0.0035 | -13.3 | 0.08 ±0.08 | -0.0016 | -8.3 |
| 1.4 | -0.0051 | -11.9 | 0.09 ±0.09 | -0.0020 | -6.0 |
| 1.6 | -0.0058 | -11.0 | 0.09 ±0.09 | -0.0018 | -4.4 |
| 2.0 | -0.0059 | -10.6 | 0.09 ±0.09 | -0.0016 | -3.7 |

## 4. Does a better-calibrated projection earn a share of the price?

The share of the books' price to move toward the projection to match what happened (0 = ignore it, 1 = believe it), unpenalised, same weeks as above. This is the question the price cares about: a projection can be better calibrated and still add nothing the books do not already have.

|  | markets | player-weeks | share: as projected | share: widened | Brier: projected | widened | books |
| --- | --- | --- | --- | --- | --- | --- | --- |
| near the money | 48,327 | 2463 | 0.07 ±0.07 | 0.09 ±0.09 | 0.2470 | 0.2412 | 0.2328 |
| long-shot overs (books 3–15%) | 20,351 | 2448 | 0.11 ±0.06 | 0.09 ±0.08 | 0.0791 | 0.0820 | 0.0758 |
| all rungs | 91,818 | 2464 | 0.09 ±0.05 | 0.09 ±0.07 | 0.1865 | 0.1847 | 0.1767 |

## 5. Reading it

- **Widening prices the projection better** (walk-forward, each week fitted on earlier ones): near the money -0.0058 Brier, z -11.0; all rungs -0.0018 Brier, z -4.4.
- Better-calibrated is not better than the books: near the money the widened projection scores 0.2412 against the books' 0.2328.
- It earns **no share near the money** (0.09 ±0.09). Better calibration is not new information: the books already carry what the projection knows, and the share is what the price uses.
- Nothing here reaches a price. The fit lives in `lib/spread-fit.mjs` and is not wired into capture: the shares in use were fitted on the projection as it was, and mixing the two would move them under the price. If the share clears zero, wire it in and refit the shares on the widened projection in the same change.
