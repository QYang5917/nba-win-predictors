# Live prediction scorecard

Updated 2026-11-29. Model frozen on 2026-11-12. Game grading checks recorded prediction times precede tip-off; timestamps alone do not independently prove publication or input availability.

## Games: 115 graded of 1000 goal (2 pending)

Invalid game predictions excluded: 0.

- **Accuracy: 65.2%** (95% Wilson interval 56.1%–73.3%; assumes independent trials)
- Always picking the home team: 51.3%
- Log loss: 0.672 (lower is better; a coin flip is 0.693)

| Model's confidence | Games | Picks won |
|---|---|---|
| 50%–60% | 29 | 72.4% |
| 60%–70% | 28 | 64.3% |
| 70%–80% | 41 | 53.7% |
| 80%–100% | 17 | 82.4% |

## Player points: 1479 graded

- **Average miss: model 5.08 pts vs season average 5.14 pts** (same 1479 player-games)
- Scored over the prediction: 53.5% (about 50% means the median is right)
- Players who didn't play (void): 74

| Version | Player-games | Average miss | Scored over the prediction |
|---|---|---|---|
| v1 (frozen 2026-11-12) | 599 | 5.27 pts | 57.9% |
| v1.1 (frozen model, lineup fix 2026-11-19) | 880 | 4.95 pts | 50.5% |

Until November 19, 2026 the live run fed the points model too many players per team, which made its predictions about 1 point too low. Predictions labelled v1.1 use the same frozen model with that fixed.

The scores above measure accuracy, not profit. Pretend $1 bets against real sportsbook lines are logged in [paper_bets.csv](paper_bets.csv); their results will be reported here once about 1,000 have finished.
