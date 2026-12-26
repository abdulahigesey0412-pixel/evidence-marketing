# Go, stop and neither lines

Use this sheet to read any “x of n” result. Every line here is a decision rule chosen by the study, not a finding.

## The interval

1. p̃ = (x + 2) ÷ (n + 4)
2. half width = 1.96 × √(p̃ × (1 − p̃) ÷ (n + 4))
3. The interval runs from p̃ minus the half width to p̃ plus the half width, never below 0 or above 100 percent.

Show each step when you work one by hand, to at least four decimals, and round only at the end. Then check the result against the table for the nearest size. If you have a calculator or code tool, use it.

**Worked:** 12 of 300. p̃ = 14 ÷ 304 = 0.0461; half width 0.0236; interval 2.2 to 7.0 percent.

**A count of zero:** the true rate is probably under 3 ÷ n. For 0 of 40, under 7.5 percent.

## Go: the smallest count that clears the floor

The lower bound must clear the floor by at least a tenth of a point.

| People | 1% | 2% | 5% | 10% | 20% | 30% | 50% |
|---|---|---|---|---|---|---|---|
| 20 | 2 | 3 | 4 | 5 | 8 | 11 | 15 |
| 30 | 3 | 3 | 5 | 7 | 11 | 14 | 21 |
| 40 | 3 | 4 | 5 | 8 | 14 | 18 | 27 |
| 50 | 3 | 4 | 6 | 10 | 16 | 22 | 33 |
| 100 | 4 | 6 | 10 | 17 | 28 | 40 | 60 |
| 150 | 5 | 7 | 14 | 23 | 40 | 57 | 88 |
| 200 | 6 | 9 | 17 | 29 | 52 | 73 | 115 |
| 300 | 8 | 12 | 23 | 41 | 74 | 106 | 168 |
| 500 | 11 | 17 | 36 | 64 | 119 | 171 | 273 |
| 1000 | 18 | 30 | 65 | 120 | 226 | 330 | 532 |

## Stop: this count or fewer

The upper bound must sit at least a tenth of a point below the floor. “none” means that no count, not even zero, can show a stop. Call a stop there a judgement.

| People | 1% | 2% | 5% | 10% | 20% | 30% | 50% |
|---|---|---|---|---|---|---|---|
| 20 | none | none | none | none | 0 | 1 | 5 |
| 30 | none | none | none | none | 1 | 3 | 9 |
| 40 | none | none | none | none | 2 | 6 | 13 |
| 50 | none | none | none | 0 | 4 | 8 | 17 |
| 100 | none | none | 0 | 3 | 11 | 20 | 40 |
| 150 | none | none | 1 | 7 | 20 | 33 | 62 |
| 200 | none | none | 3 | 11 | 28 | 47 | 85 |
| 300 | none | 0 | 7 | 19 | 46 | 74 | 132 |
| 500 | none | 3 | 14 | 36 | 81 | 129 | 227 |
| 1000 | 2 | 10 | 35 | 80 | 174 | 270 | 468 |

Anything between the two lines is neither: change one thing and run it again with fresh people.

## Two arms

Go only when the leading arm has at least 40 actions and at least twice the other arm’s rate. With fewer than 40 in the leading arm, report the counts and decide nothing. `TEST_PROTOCOL.md`, section 1.4, has the interval for a difference.
