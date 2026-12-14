# Live prediction scorecard

Updated 2026-12-13. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 188 graded of 1000 goal (2 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 64.9%** (95% Wilson interval 57.8%–71.4%; assumes independent trials)
- Always picking the home team: 50.0%
- Log loss: 0.681 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 56 | 69.6% |
| 60%–70% | 46 | 58.7% |
| 70%–80% | 56 | 62.5% |
| 80%–100% | 30 | 70.0% |

## Player points: 2419 graded

- **Average miss: model 5.09 pts vs season average 5.19 pts** (same 2419 player-games)
- Scored over the prediction: 52.7% (about 50% means the median is right)
- Players who didn't play (void): 133

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 1820 | 5.03 pts | 50.9% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
