# Live prediction scorecard

Updated 2026-12-18. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 219 graded of 1000 goal (12 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 65.3%** (95% Wilson interval 58.8%–71.3%; assumes independent trials)
- Always picking the home team: 50.2%
- Log loss: 0.669 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 66 | 68.2% |
| 60%–70% | 56 | 58.9% |
| 70%–80% | 61 | 63.9% |
| 80%–100% | 36 | 72.2% |

## Player points: 2811 graded

- **Average miss: model 5.08 pts vs season average 5.18 pts** (same 2811 player-games)
- Scored over the prediction: 52.6% (about 50% means the median is right)
- Players who didn't play (void): 167

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 2212 | 5.03 pts | 51.2% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
