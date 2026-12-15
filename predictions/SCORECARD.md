# Live prediction scorecard

Updated 2026-12-15. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 201 graded of 1000 goal (0 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 65.2%** (95% Wilson interval 58.4%–71.4%; assumes independent trials)
- Always picking the home team: 50.7%
- Log loss: 0.672 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 59 | 67.8% |
| 60%–70% | 49 | 59.2% |
| 70%–80% | 60 | 65.0% |
| 80%–100% | 33 | 69.7% |

## Player points: 2580 graded

- **Average miss: model 5.11 pts vs season average 5.21 pts** (same 2580 player-games)
- Scored over the prediction: 52.6% (about 50% means the median is right)
- Players who didn't play (void): 147

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 1981 | 5.07 pts | 51.0% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
