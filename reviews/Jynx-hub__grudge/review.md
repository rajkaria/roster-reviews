# Review: Jynx-hub/grudge

- Review id: `Jynx-hub__grudge-20261216143004`
- Created: 2026-12-16T14:30:04.412Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 24 | 0 | $27.58 | too young | too young | too young | 16.7% | — | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 | 29 | 3 | unknown (0/29 priced) | 80.9% | 33.3% | 2.2% | 55.2% | — | A |

## Notes

- 50 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 29 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
