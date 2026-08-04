# Source Manifest: Raw NBA Data

## Source
* **Page/URL:** [NBA Basketball Database](https://www.kaggle.com/datasets/wyattowalsh/basketball)
* **Provider / Author:** Wyatt Walsh (Kaggle)
* **Dataset Name:** NBA Basketball Database

## Version & Retrieval
* **Dataset Version / Usability Score:** v8.24
* **Download Timestamp:** 2026-08-03T16:00:00Z
* **Hash (SHA-256):** `8145cbb7586e6c0a5fbc9ad73b1ed7badb5004182ac66ac069a07dddc8490ada`

## Coverage
* **Seasons Covered:** 1946–47 through 2024–25 (65,000+ total games).
* **Included Granularity:** Play-by-play events, team box scores, player statistics, and game schedules.

## Exclusions
* **Excluded Game Types:** Pre-season games, All-Star exhibition games, and Summer League games (only regular season and official playoff games are ingested for the target unit).
* **Incomplete Records:** Any game lacking complete team box scores or scheduled start timestamps prior to 1980.

## Legal & Usage
* **License:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
* **Usage Constraints:** Non-commercial, internal academic/portfolio model development only.

## Storage
* **Original Download Archive:** `data/raw/archive.zip`
* **Extracted Database Target:** `data/raw/nba.sqlite` (or `nba.duckdb`)