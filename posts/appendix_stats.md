# Appendix: Year-by-year predictions for all models

## Standardized model comparison

The tables below show the predicted MVP, the actual MVP, and the actual MVP's
rank in the model's season-level ranking. V1A and V1B include the complete
1990–2026 walk-forward history. The other models use the common 2017–2026 test
window. The metric tables use that same 2017–2026 test window for every model,
so the results match the comparison summary at the end of this appendix.

### V1A: Linear regression

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 1990 | Michael Jordan | Magic Johnson | 2 |
| 1991 | Michael Jordan | Michael Jordan | 1 |
| 1992 | Michael Jordan | Michael Jordan | 1 |
| 1993 | Michael Jordan | Charles Barkley | 2 |
| 1994 | David Robinson | Hakeem Olajuwon | 2 |
| 1995 | David Robinson | David Robinson | 1 |
| 1996 | Michael Jordan | Michael Jordan | 1 |
| 1997 | Karl Malone | Karl Malone | 1 |
| 1998 | Karl Malone | Michael Jordan | 2 |
| 1999 | Karl Malone | Karl Malone | 1 |
| 2000 | Shaquille O'Neal | Shaquille O'Neal | 1 |
| 2001 | Shaquille O'Neal | Allen Iverson | 12 |
| 2002 | Shaquille O'Neal | Tim Duncan | 2 |
| 2003 | Kevin Garnett | Tim Duncan | 4 |
| 2004 | Kevin Garnett | Kevin Garnett | 1 |
| 2005 | Kevin Garnett | Steve Nash | 30 |
| 2006 | LeBron James | Steve Nash | 18 |
| 2007 | Kevin Garnett | Dirk Nowitzki | 2 |
| 2008 | LeBron James | Kobe Bryant | 4 |
| 2009 | LeBron James | LeBron James | 1 |
| 2010 | LeBron James | LeBron James | 1 |
| 2011 | LeBron James | Derrick Rose | 9 |
| 2012 | LeBron James | LeBron James | 1 |
| 2013 | LeBron James | LeBron James | 1 |
| 2014 | Kevin Durant | Kevin Durant | 1 |
| 2015 | Anthony Davis | Stephen Curry | 2 |
| 2016 | Stephen Curry | Stephen Curry | 1 |
| 2017 | LeBron James | Russell Westbrook | 3 |
| 2018 | LeBron James | James Harden | 2 |
| 2019 | James Harden | Giannis Antetokounmpo | 2 |
| 2020 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 | Giannis Antetokounmpo | Nikola Jokić | 3 |
| 2022 | Nikola Jokić | Nikola Jokić | 1 |
| 2023 | Joel Embiid | Joel Embiid | 1 |
| 2024 | Giannis Antetokounmpo | Nikola Jokić | 3 |
| 2025 | Giannis Antetokounmpo | Shai Gilgeous-Alexander | 3 |
| 2026 | Nikola Jokić | Shai Gilgeous-Alexander | 2 |

| Metric | Result |
|---|---:|
| Top-1 | 30.00% (3/10) |
| Top-2 | 60.00% (6/10) |
| Top-3 | 100.00% (10/10) |
| MRR | 0.5833 |

### V1B: Better linear regression

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 1990 | Michael Jordan | Magic Johnson | 2 |
| 1991 | Michael Jordan | Michael Jordan | 1 |
| 1992 | Michael Jordan | Michael Jordan | 1 |
| 1993 | Charles Barkley | Charles Barkley | 1 |
| 1994 | Hakeem Olajuwon | Hakeem Olajuwon | 1 |
| 1995 | David Robinson | David Robinson | 1 |
| 1996 | Michael Jordan | Michael Jordan | 1 |
| 1997 | Karl Malone | Karl Malone | 1 |
| 1998 | Karl Malone | Michael Jordan | 2 |
| 1999 | Karl Malone | Karl Malone | 1 |
| 2000 | Shaquille O'Neal | Shaquille O'Neal | 1 |
| 2001 | Shaquille O'Neal | Allen Iverson | 3 |
| 2002 | Chris Webber | Tim Duncan | 2 |
| 2003 | Tim Duncan | Tim Duncan | 1 |
| 2004 | Kevin Garnett | Kevin Garnett | 1 |
| 2005 | Amar'e Stoudemire | Steve Nash | 11 |
| 2006 | LeBron James | Steve Nash | 26 |
| 2007 | Dirk Nowitzki | Dirk Nowitzki | 1 |
| 2008 | Kobe Bryant | Kobe Bryant | 1 |
| 2009 | LeBron James | LeBron James | 1 |
| 2010 | LeBron James | LeBron James | 1 |
| 2011 | LeBron James | Derrick Rose | 2 |
| 2012 | LeBron James | LeBron James | 1 |
| 2013 | LeBron James | LeBron James | 1 |
| 2014 | Kevin Durant | Kevin Durant | 1 |
| 2015 | Stephen Curry | Stephen Curry | 1 |
| 2016 | Stephen Curry | Stephen Curry | 1 |
| 2017 | Kevin Durant | Russell Westbrook | 6 |
| 2018 | James Harden | James Harden | 1 |
| 2019 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2020 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 | Joel Embiid | Nikola Jokić | 3 |
| 2022 | Giannis Antetokounmpo | Nikola Jokić | 2 |
| 2023 | Giannis Antetokounmpo | Joel Embiid | 3 |
| 2024 | Shai Gilgeous-Alexander | Nikola Jokić | 4 |
| 2025 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |
| 2026 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |

| Metric | Result |
|---|---:|
| Top-1 | 50.00% (5/10) |
| Top-2 | 60.00% (6/10) |
| Top-3 | 80.00% (8/10) |
| MRR | 0.6583 |

### V2: Random forest regression

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 2017 | Isaiah Thomas | Russell Westbrook | 6 |
| 2018 | James Harden | James Harden | 1 |
| 2019 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2020 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 | Joel Embiid | Nikola Jokić | 2 |
| 2022 | Giannis Antetokounmpo | Nikola Jokić | 2 |
| 2023 | Nikola Jokić | Joel Embiid | 3 |
| 2024 | Shai Gilgeous-Alexander | Nikola Jokić | 2 |
| 2025 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |
| 2026 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |

| Metric | Result |
|---|---:|
| Top-1 | 50.00% (5/10) |
| Top-2 | 80.00% (8/10) |
| Top-3 | 90.00% (9/10) |
| MRR | 0.7000 |

### V3: Gradient-boosted regression

These are the tuned best-configuration results.

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 2017 | Isaiah Thomas | Russell Westbrook | 5 |
| 2018 | James Harden | James Harden | 1 |
| 2019 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2020 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 | Joel Embiid | Nikola Jokić | 2 |
| 2022 | Nikola Jokić | Nikola Jokić | 1 |
| 2023 | Nikola Jokić | Joel Embiid | 4 |
| 2024 | Nikola Jokić | Nikola Jokić | 1 |
| 2025 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |
| 2026 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |

| Metric | Result |
|---|---:|
| Top-1 | 70.00% (7/10) |
| Top-2 | 80.00% (8/10) |
| Top-3 | 80.00% (8/10) |
| MRR | 0.7950 |

### V4: LambdaMART learning-to-rank

These are the fixed graded-label test results; the winner-weighted run has the
same MVP ranks and headline accuracy metrics for this window.

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 2017 | James Harden | Russell Westbrook | 3 |
| 2018 | James Harden | James Harden | 1 |
| 2019 | James Harden | Giannis Antetokounmpo | 2 |
| 2020 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 | Joel Embiid | Nikola Jokić | 2 |
| 2022 | Nikola Jokić | Nikola Jokić | 1 |
| 2023 | Giannis Antetokounmpo | Joel Embiid | 3 |
| 2024 | Shai Gilgeous-Alexander | Nikola Jokić | 2 |
| 2025 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |
| 2026 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |

| Metric | Result |
|---|---:|
| Top-1 | 50.00% (5/10) |
| Top-2 | 80.00% (8/10) |
| Top-3 | 100.00% (10/10) |
| MRR | 0.7167 |

### V5++: Advanced stats

These are the controlled `B_core_advanced` results.

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 2017 | Isaiah Thomas | Russell Westbrook | 5 |
| 2018 | James Harden | James Harden | 1 |
| 2019 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2020 | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 | Nikola Jokić | Nikola Jokić | 1 |
| 2022 | Nikola Jokić | Nikola Jokić | 1 |
| 2023 | Nikola Jokić | Joel Embiid | 2 |
| 2024 | Nikola Jokić | Nikola Jokić | 1 |
| 2025 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |
| 2026 | Shai Gilgeous-Alexander | Shai Gilgeous-Alexander | 1 |

| Metric | Result |
|---|---:|
| Top-1 | 80.00% (8/10) |
| Top-2 | 90.00% (9/10) |
| Top-3 | 90.00% (9/10) |
| MRR | 0.8700 |

## Summary

Each number represents the actual MVP's predicted finish in the 2017–2026
test window.

| Season | V1A | V1B | V2 | V3 | V4 | V5++ |
|---:|---:|---:|---:|---:|---:|---:|
| 2017 | 3 | 6 | 6 | 5 | 3 | 5 |
| 2018 | 2 | 1 | 1 | 1 | 1 | 1 |
| 2019 | 2 | 1 | 1 | 1 | 2 | 1 |
| 2020 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2021 | 3 | 3 | 2 | 2 | 2 | 1 |
| 2022 | 1 | 2 | 2 | 1 | 1 | 1 |
| 2023 | 1 | 3 | 3 | 4 | 3 | 2 |
| 2024 | 3 | 4 | 2 | 1 | 2 | 1 |
| 2025 | 3 | 1 | 1 | 1 | 1 | 1 |
| 2026 | 2 | 1 | 1 | 1 | 1 | 1 |
| Top-1 | 30% | 50% | 50% | 70% | 50% | 80% |
| Top-2 | 60% | 60% | 80% | 80% | 80% | 90% |
| Top-3 | 100% | 80% | 90% | 80% | 100% | 90% |
| MRR | 0.5833 | 0.6583 | 0.7000 | 0.7950 | 0.7167 | 0.8700 |
