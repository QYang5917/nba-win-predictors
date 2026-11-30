# Live prediction scorecard

Updated 2026-11-30. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 117 graded of 1000 goal (7 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 65.8%** (95% Wilson interval 56.8%–73.8%; assumes independent trials)
- Always picking the home team: 51.3%
- Log loss: 0.668 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 30 | 73.3% |
| 60%–70% | 28 | 64.3% |
| 70%–80% | 42 | 54.8% |
| 80%–100% | 17 | 82.4% |

## Player points: 1502 graded

- **Average miss: model 5.10 pts vs season average 5.16 pts** (same 1502 player-games)
- Scored over the prediction: 53.5% (about 50% means the median is right)
- Players who didn't play (void): 75

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 903 | 4.99 pts | 50.5% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
