Topics from publicly-accessible forums are included in the DNN site map:

<img width="531" height="313" alt="image" src="https://github.com/user-attachments/assets/bcdc4295-9269-4005-ac25-37e364fd2cfe" />

## Change Frequency Algorithm

Determined by topic age and reply activity:

| Frequency  | Condition |
|------------|-----------|
| **Hourly** | ≤ 7 days old AND ≥ 5 replies AND replies spanned ≤ 3 days |
| **Daily**  | ≤ 30 days old AND (≥ 2 replies OR reply window ≤ 7 days) |
| **Weekly** | ≤ 120 days old OR (has replies AND reply window ≤ 30 days) |
| **Monthly**| ≤ 365 days old |
| **Yearly** | Everything else |

---

## Priority Algorithm

Base score of **0.5**, adjusted by the following, clamped to **[0.1 – 1.0]**:

| Factor | Adjustment |
|--------|-----------|
| Reply count (capped at 20) | +0.015 per reply (max +0.30) |
| Discussion window ≥ 30 days | +0.10 |
| Discussion window ≥ 7 days | +0.05 |
| Last modified ≤ 7 days ago | +0.10 |
| Last modified ≤ 30 days ago | +0.05 |
| Likes ≥ 2× forum average | +0.20 |
| Likes ≥ 1.25× forum average | +0.10 |
| Likes ≥ 1× forum average | +0.05 |
| Likes < 1× forum average | −0.05 |
| Likes < 0.5× forum average | −0.10 |
| Has likes, no forum average to compare | +0.10 |
| No likes | +0.00 |

---
