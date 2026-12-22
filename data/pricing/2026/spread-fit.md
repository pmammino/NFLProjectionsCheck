# Is the projection's band too narrow? — 2026

86,197 live markets (every rung of every ladder) with a graded outcome, weeks 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15. Every projection is the one that capture actually had, rebuilt from git history.

## 1. Is the band too narrow?

The projection's own P(over) against how often the over happened, all rungs, all weeks. A band that is too narrow prices tails it should not: a 1% over that happens 4% of the time. `widened` applies the best single multiplier (descriptive, fitted on these same rows).

**yards** (passYds, rushYds, recYds) — best multiplier 1.60

| projection says | rungs | projection | widened | happened |
| --- | --- | --- | --- | --- |
| 0–3% | 7,376 | 0.9% | 5.7% | 9.7% |
| 3–10% | 6,186 | 6.2% | 16.7% | 13.3% |
| 10–25% | 8,387 | 17.0% | 27.4% | 21.8% |
| 25–50% | 11,843 | 37.9% | 42.3% | 37.4% |
| 50–75% | 15,873 | 62.4% | 57.9% | 55.2% |
| 75–90% | 7,099 | 82.0% | 71.8% | 73.4% |
| 90–100% | 1,726 | 93.6% | 83.3% | 84.0% |

**counts** (passAtt, completions, rushAtt, receptions) — best multiplier 1.30

| projection says | rungs | projection | widened | happened |
| --- | --- | --- | --- | --- |
| 0–3% | 2,471 | 1.1% | 3.5% | 8.5% |
| 3–10% | 3,233 | 6.3% | 11.8% | 10.0% |
| 10–25% | 4,858 | 17.1% | 23.1% | 17.8% |
| 25–50% | 6,756 | 38.0% | 40.6% | 37.2% |
| 50–75% | 6,616 | 61.7% | 59.1% | 58.8% |
| 75–90% | 2,993 | 82.0% | 76.1% | 79.5% |
| 90–100% | 780 | 93.6% | 88.3% | 81.9% |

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

Each week on its own (best multiplier from that week's rows alone; – under 150 rows):

| group | wk 1 | wk 2 | wk 3 | wk 4 | wk 5 | wk 6 | wk 7 | wk 8 | wk 9 | wk 10 | wk 11 | wk 12 | wk 13 | wk 14 | wk 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| yards | 2.50 | 2.50 | 1.20 | 2.50 | 1.70 | 1.40 | 1.60 | 1.70 | 1.50 | 1.70 | 1.60 | 1.40 | 1.80 | 1.50 | 1.60 |
| counts | 2.50 | – | – | 1.30 | 1.20 | 1.70 | 1.10 | 1.50 | 1.10 | 1.50 | 1.50 | 1.20 | 1.30 | 1.20 | 1.30 |

It is above 1 everywhere it can be measured, but how far above moves with the week and the amount of ladder. That is why the used number is pooled, marked down and capped rather than the best fit.

## 3. Walk-forward: does it price the projection better?

Weeks 2, 3, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, each priced with the multiplier fitted on the weeks before it. Projection-alone Brier against what happened (lower is better); the difference is widened − as-projected, clustered by player-week, so negative is better.

|  | markets | player-weeks | as projected | widened | widened − projected | log-loss: projected → widened |
| --- | --- | --- | --- | --- | --- | --- |
| near the money | 44,683 | 2296 | 0.2475 | 0.2417 | -0.0059 (z -10.7) | 0.7056 → 0.6850 |
| long-shot overs (books 3–15%) | 18,859 | 2282 | 0.0803 | 0.0830 | +0.0028 (z 4.3) | 0.3448 → 0.3212 |
| all rungs | 84,853 | 2297 | 0.1873 | 0.1853 | -0.0020 (z -4.5) | 0.5784 → 0.5588 |

## 3b. Does the cap decide it?

The same walk-forward under other caps, so the choice of cap does not quietly decide the answer (Brier difference widened − projected, and the share near the money):

| cap | near the money: Brier | z | share near the money | all rungs: Brier | z |
| --- | --- | --- | --- | --- | --- |
| 1.2 | -0.0035 | -13.0 | 0.07 ±0.08 | -0.0017 | -8.2 |
| 1.4 | -0.0052 | -11.6 | 0.08 ±0.09 | -0.0021 | -6.0 |
| 1.6 | -0.0058 | -10.7 | 0.08 ±0.09 | -0.0020 | -4.5 |
| 2.0 | -0.0059 | -10.4 | 0.09 ±0.09 | -0.0018 | -3.8 |

## 4. Does a better-calibrated projection earn a share of the price?

The share of the books' price to move toward the projection to match what happened (0 = ignore it, 1 = believe it), unpenalised, same weeks as above. This is the question the price cares about: a projection can be better calibrated and still add nothing the books do not already have.

|  | markets | player-weeks | share: as projected | share: widened | Brier: projected | widened | books |
| --- | --- | --- | --- | --- | --- | --- | --- |
| near the money | 44,683 | 2296 | 0.06 ±0.07 | 0.08 ±0.09 | 0.2475 | 0.2417 | 0.2333 |
| long-shot overs (books 3–15%) | 18,859 | 2282 | 0.09 ±0.06 | 0.07 ±0.08 | 0.0803 | 0.0830 | 0.0767 |
| all rungs | 84,853 | 2297 | 0.08 ±0.05 | 0.08 ±0.07 | 0.1873 | 0.1853 | 0.1773 |

## 5. Reading it

- **Widening prices the projection better** (walk-forward, each week fitted on earlier ones): near the money -0.0059 Brier, z -10.7; all rungs -0.0020 Brier, z -4.5.
- Better-calibrated is not better than the books: near the money the widened projection scores 0.2417 against the books' 0.2333.
- It earns **no share near the money** (0.08 ±0.09). Better calibration is not new information: the books already carry what the projection knows, and the share is what the price uses.
- Nothing here reaches a price. The fit lives in `lib/spread-fit.mjs` and is not wired into capture: the shares in use were fitted on the projection as it was, and mixing the two would move them under the price. If the share clears zero, wire it in and refit the shares on the widened projection in the same change.
