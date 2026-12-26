# Live prediction scorecard

Updated 2026-12-26. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 280 graded of 1000 goal (6 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 63.6%** (95% Wilson interval 57.8%–69.0%; assumes independent trials)
- Always picking the home team: 48.9%
- Log loss: 0.671 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 80 | 66.2% |
| 60%–70% | 80 | 53.8% |
| 70%–80% | 75 | 64.0% |
| 80%–100% | 45 | 75.6% |

## Player points: 3571 graded

- **Average miss: model 5.10 pts vs season average 5.20 pts** (same 3571 player-games)
- Scored over the prediction: 52.2% (about 50% means the median is right)
- Players who didn't play (void): 225

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 2972 | 5.07 pts | 51.1% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
