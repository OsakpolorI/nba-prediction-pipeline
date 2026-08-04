# Prediction Contract: NBA Home-Win Probability

### 1. Prediction Timestamp ($t_{\text{pred}}$)
* **Definition:** `scheduled_start_time - 15 minutes`
* **Rule:** No feature computation or raw data ingestion may use records with event timestamps $t \ge t_{\text{pred}}$.

### 2. Unit of Observation
* **Definition:** A single scheduled NBA regular-season game between a designated Home Team and Away Team.
* **Primary Key:** `game_id` (from the canonical game table).

### 3. Target Variable
* **Definition:** Binary indicator $Y \in \{0, 1\}$
  * $Y = 1$: Home team wins (`home_score > visitor_score`)
  * $Y = 0$: Away team wins (`home_score < visitor_score`)

### 4. Eligible Information
* Historical game outcomes completed strictly before $t_{\text{pred}}$.
* Pre-game team statistics (e.g., rolling win percentage, rest days between games, head-to-head historical records).
* Rolling advanced efficiency metrics (e.g., Net Rating, Offensive/Defensive Ratings) computed strictly on prior completed games.
* Home/Away status indicator.

### 5. Forbidden (Future) Information
* Final box score statistics (e.g., points, rebounds, assists, field-goal percentage of the target game).
* In-game play-by-play events or live box scores.
* Post-game injury status or lineup changes updated after $t_{\text{pred}}$.
* Any statistics or aggregate rollups incorporating games played at or after $t_{\text{pred}}$.

### 6. Scope & Operational Boundary
* **Included:** Pre-game binary home-win probability estimation for NBA regular-season games.
* **Excluded:** Live in-game betting, point spread/totals regression, player proposition modeling, pre-season, and playoff games.