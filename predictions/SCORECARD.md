# Live prediction scorecard

Updated 2027-01-01. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 326 graded of 1000 goal (6 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 66.3%** (95% Wilson interval 61.0%–71.2%; assumes independent trials)
- Always picking the home team: 50.9%
- Log loss: 0.650 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 93 | 66.7% |
| 60%–70% | 93 | 58.1% |
| 70%–80% | 87 | 67.8% |
| 80%–100% | 53 | 77.4% |

## Player points: 4140 graded

- **Average miss: model 5.06 pts vs season average 5.17 pts** (same 4140 player-games)
- Scored over the prediction: 52.3% (about 50% means the median is right)
- Players who didn't play (void): 264

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 3541 | 5.03 pts | 51.3% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
