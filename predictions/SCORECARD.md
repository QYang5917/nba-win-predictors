# Live prediction scorecard

Updated 2026-12-28. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 298 graded of 1000 goal (0 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 64.8%** (95% Wilson interval 59.2%–70.0%; assumes independent trials)
- Always picking the home team: 49.7%
- Log loss: 0.667 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 86 | 67.4% |
| 60%–70% | 85 | 55.3% |
| 70%–80% | 79 | 65.8% |
| 80%–100% | 48 | 75.0% |

## Player points: 3790 graded

- **Average miss: model 5.08 pts vs season average 5.18 pts** (same 3790 player-games)
- Scored over the prediction: 52.3% (about 50% means the median is right)
- Players who didn't play (void): 237

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 3191 | 5.04 pts | 51.2% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
