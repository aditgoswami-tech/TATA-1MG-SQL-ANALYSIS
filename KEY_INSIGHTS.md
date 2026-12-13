# Key Insights

All values below are transcribed from the supplied MySQL Workbench screenshots.

## Order performance
- Visible AOV: **1,162.806459**.
- Total orders, delivered orders, and delivered revenue are not visible in the supplied Q1 result screenshot.

## City-wise orders
| Rank | City | Orders | Share |
|---:|---|---:|---:|
| 1 | Delhi | 5,022 | 16.74% |
| 2 | Bengaluru | 4,501 | 15.00% |
| 3 | Mumbai | 3,929 | 13.10% |
| 4 | Hyderabad | 2,451 | 8.17% |
| 5 | Pune | 2,105 | 7.02% |
| 6 | Chennai | 1,899 | 6.33% |
| 7 | Gurugram | 1,706 | 5.69% |
| 8 | Kolkata | 1,536 | 5.12% |
| 9 | Jaipur | 1,534 | 5.11% |
| 10 | Noida | 1,520 | 5.07% |

## Express delivery
| City | Orders with duration | Late express orders (%) |
|---|---:|---:|
| Pune | 723 | 28.22% |
| Delhi | 1,612 | 8.13% |
| Gurugram | 559 | 8.05% |
| Mumbai | 1,255 | 7.97% |
| Chennai | 661 | 7.56% |
| Bengaluru | 1,499 | 7.47% |
| Hyderabad | 826 | 7.02% |
| Noida | 506 | 6.72% |
| Jaipur | 489 | 6.54% |
| Kolkata | 491 | 6.11% |

## Fever & Cold sales growth
| Region | Sales 2025 | Sales 2026 | YoY growth |
|---|---:|---:|---:|
| North | 41,355.33 | 79,584.56 | 92.44% |
| Central | 2,774.54 | 4,518.14 | 62.85% |
| West | 27,714.69 | 41,309.46 | 49.05% |
| South | 33,647.24 | 43,450.37 | 29.14% |
| East | 5,766.27 | 7,100.83 | 23.14% |

## Product substitution
| Category | Total items | Switched items | Switched % | Customer savings |
|---|---:|---:|---:|---:|
| Diabetes | 8,575 | 1,519 | 17.71% | 275,291.91 |
| Digestive | 6,204 | 1,138 | 18.34% | 136,323.14 |
| Cardiac | 7,618 | 1,419 | 18.63% | 134,352.50 |
| Pain Relief | 6,303 | 1,128 | 17.90% | 133,133.65 |
| Fever & Cold | 9,343 | 1,389 | 14.87% | 98,808.10 |

**Interpretation caution:** The SQL output labels the final measure `CUSTOMER_SAVINGS`. Its business meaning depends on the accuracy of the original selling-price baseline and actual charged unit price.
