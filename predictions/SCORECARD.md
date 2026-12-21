# Live prediction scorecard

Updated 2026-12-21. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 245 graded of 1000 goal (10 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 64.9%** (95% Wilson interval 58.7%–70.6%; assumes independent trials)
- Always picking the home team: 50.2%
- Log loss: 0.670 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 76 | 67.1% |
| 60%–70% | 62 | 58.1% |
| 70%–80% | 68 | 64.7% |
| 80%–100% | 39 | 71.8% |

## Player points: 3137 graded

- **Average miss: model 5.07 pts vs season average 5.17 pts** (same 3137 player-games)
- Scored over the prediction: 52.5% (about 50% means the median is right)
- Players who didn't play (void): 194

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 2538 | 5.03 pts | 51.3% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
