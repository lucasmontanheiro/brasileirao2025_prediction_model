# Brasileirão Série A 2025 — Prediction Model (Elo + Poisson + Monte Carlo)

This project estimates **round-by-round probabilities** for:

- **Champion** (1st place)
- **Relegation** (bottom 4)

It uses:
1. **Elo Rating System** — quantifies team strength from past results.
2. **Poisson Goal Model** — predicts score distributions for future matches.
3. **Monte Carlo Simulation** — simulates thousands of possible seasons.

---

## 1️⃣ Elo Rating System

**Purpose:** Turn match results into a continuously updated measure of team strength.

**Terminology:**
- **Elo rating**: single number representing team strength.
- **Baseline rating**: starting score for all teams (1500 here).
- **K-factor**: controls rating movement speed.
- **Home advantage**: fixed boost to home team rating before expectation calculation (+60 here).
- **Expected score**: probability of win/draw/loss from rating difference.
- **Actual score**: 1 for win, 0.5 for draw, 0 for loss.
- **Goal-difference multiplier**: bigger wins adjust ratings slightly more.

**Workflow:**
1. Start all teams at 1500 Elo.
2. For each played match:
   - Add home advantage to home rating.
   - Calculate expected score.
   - Compare with actual result.
   - Adjust both teams’ ratings by K × difference × goal diff multiplier.
3. End with a table of current strengths.

**Example:**
```
Team A Elo = 1520
Team B Elo = 1480
ΔElo = (1520 + 60) - 1480 = 100
Expected home win prob ≈ 0.64
Result: Home wins by 2 goals → ratings shift up for Team A, down for Team B.
```

---

## 2️⃣ Poisson Goal Model

**Purpose:** Predict plausible scorelines for unplayed matches using team strengths.

**Terminology:**
- **λ (lambda)**: mean goals expected for a team in the match.
- **Baseline goals**: average total goals per match (2.4 here).
- **Log-ratio model**: scales λ up or down based on Elo difference:
  ```
  λ_home = base * exp(k * ΔElo)
  λ_away = base * exp(-k * ΔElo)
  ```
  where `base` = BASE_GOALS / 2, `ΔElo` = (home Elo + home_adv) - away Elo.
- **Clamp**: prevent λ from being unrealistically low or high.

**Why Poisson?**
- Football goals often follow a Poisson distribution (many 0,1,2; rare 5+).
- Lets you simulate draws, big wins, and realistic score spreads.

**Example:**
```
Team A Elo = 1600
Team B Elo = 1500
ΔElo = (1600 + 60) - 1500 = 160
Base = 1.2
λ_home ≈ 1.2 * exp(0.00288 * 160) ≈ 1.77
λ_away ≈ 0.81
→ Simulate with Poisson(1.77) for home, Poisson(0.81) for away.
```

---

## 3️⃣ Monte Carlo Simulation

**Purpose:** Explore the entire distribution of possible league outcomes.

**Terminology:**
- **Simulation run (trial)**: one “what if” version of the rest of the season.
- **Monte Carlo**: many random trials to estimate probabilities.
- **Bootstrap starting table**: real table from played matches.
- **Random draws**: goals for each unplayed match ~ Poisson(λ).
- **Aggregate**: count titles, relegations, and position finishes.

**Workflow:**
1. Take the real current table.
2. For each simulation:
   - For each unplayed match:
     - Draw scoreline from Poisson(λ_home), Poisson(λ_away).
     - Update the table.
   - Record champion, relegated teams, and positions.
3. After many simulations (20,000 here):
   - Probability = count / N_sim for each event.

**Example:**
```
Remaining match: Team A vs Team B
λ_home = 1.77, λ_away = 0.81
Simulated score: 2-0 → Team A gets 3 pts
Repeat for all matches → sort table → record outcomes.
```

---

## 4️⃣ Standings Rules (Simplified)

Ranking order used here:
1. Points
2. Goal Difference
3. Goals Scored
4. Alphabetical

CBF’s official rules add wins and head-to-head before goals scored. For probabilities, this simplification is fine.

---

## Mini Synthetic Example (4 Teams, 5 Matches Left)

**Teams:** A, B, C, D  
**Elo start:** A:1600, B:1500, C:1480, D:1400  
**Remaining matches:**
- A vs B (λ ≈ 1.77 vs 0.81)
- C vs D (λ ≈ 1.34 vs 1.06)
- A vs C
- B vs D
- A vs D

**Simulation logic:**
- Use Poisson to draw scores for each.
- Update standings after each match.
- Repeat 1000 times.
- Count how often each team is 1st, bottom 2, etc.

**Sample outcome from one run:**
```
A  - 3 wins, 0 draws, 0 losses → 9 pts → 1st
B  - 1 win, 0 draws, 2 losses → 3 pts → 3rd
C  - 1 win, 0 draws, 2 losses → 3 pts → 4th
D  - 1 win, 0 draws, 2 losses → 3 pts → 2nd
```

**Probabilities after 1000 sims:**
```
Team A: Title 78%, Relegation 0%
Team B: Title 12%, Relegation 40%
Team C: Title 5%,  Relegation 55%
Team D: Title 5%,  Relegation 5%
```

---

## Summary Diagram

```text
[ Past Matches ] --(Elo)--> [ Team Ratings ]
      |                              |
      |                              v
      |                        (Poisson λ)
      |                              |
      v                              v
[ Remaining Fixtures ] -----> [ Simulate Season (Monte Carlo) ]
                                      |
                                      v
                           [ Probabilities Table ]
```

---

## Next Steps for Study

- **Backtesting**: run on past seasons and compare predictions to reality.
- **Model tuning**: adjust `HOME_ADV_ELO`, `BASE_GOALS`, `K_ELO`, `N_SIM`.
- **Data enrichment**: add player stats, injuries, betting odds.
- **Tie-breaker accuracy**: match exact CBF rules for realism.
- **Uncertainty analysis**: how sensitive are results to parameter changes?

---

**Tip:** Think of this in AI terms:
- Elo ≈ *representation learning* (map past matches → strength embedding)
- Poisson ≈ *likelihood model* (predict goals from embeddings)
- Monte Carlo ≈ *sampling from the model* (generate futures, measure frequencies)
