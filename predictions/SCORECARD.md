# Live prediction scorecard

Updated 2026-12-08. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 161 graded of 1000 goal (0 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 66.5%** (95% Wilson interval 58.9%–73.3%; assumes independent trials)
- Always picking the home team: 51.6%
- Log loss: 0.667 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 44 | 72.7% |
| 60%–70% | 39 | 59.0% |
| 70%–80% | 53 | 62.3% |
| 80%–100% | 25 | 76.0% |

## Player points: 2061 graded

- **Average miss: model 5.12 pts vs season average 5.20 pts** (same 2061 player-games)
- Scored over the prediction: 53.1% (about 50% means the median is right)
- Players who didn't play (void): 115

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 1462 | 5.06 pts | 51.2% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
