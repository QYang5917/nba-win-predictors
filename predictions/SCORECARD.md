# Live prediction scorecard

Updated 2026-12-02. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 132 graded of 1000 goal (11 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 65.2%** (95% Wilson interval 56.7%–72.7%; assumes independent trials)
- Always picking the home team: 51.5%
- Log loss: 0.679 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 35 | 74.3% |
| 60%–70% | 34 | 58.8% |
| 70%–80% | 45 | 57.8% |
| 80%–100% | 18 | 77.8% |

## Player points: 1685 graded

- **Average miss: model 5.10 pts vs season average 5.17 pts** (same 1685 player-games)
- Scored over the prediction: 53.4% (about 50% means the median is right)
- Players who didn't play (void): 92

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 1086 | 5.01 pts | 50.8% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
