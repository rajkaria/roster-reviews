# Review: bardhojorgo22-beep/con-my-agent

- Review id: `bardhojorgo22-beep__con-my-agent-20261231110710`
- Created: 2026-12-31T11:07:10.170Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1f00a275fa9c` | Claude Code · claude-opus-5-6 | 7 | 0 | unknown (0/7 priced) | too young | too young | too young | 71.4% | — | A |
| `229c0ed37e38` | Claude Code · claude-sonnet-5-6 (rules unknown) | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 100.0% | — | A |
| `a0797113d076` | Claude Code · claude-haiku-5-5 | 1 | 0 | $0.00 | too young | too young | too young | 100.0% | — | A |
| `ccb50db944c3` | Claude Code · claude-sonnet-5-6 (rules e3b0c4) | 6 | 0 | unknown (0/6 priced) | too young | too young | too young | 100.0% | — | A |

## Notes

- 15 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 14 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
