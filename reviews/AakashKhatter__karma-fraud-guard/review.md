# Review: AakashKhatter/karma-fraud-guard

- Review id: `AakashKhatter__karma-fraud-guard-20261216143002`
- Created: 2026-12-16T14:30:02.422Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 2 | 0 | $8.74 | too young | too young | too young | 0.0% | — | A |
| `518d4e106433` | Claude Code · claude-opus-5-5 (rules unknown) | 1 | 0 | $14.63 | too young | too young | too young | 0.0% | — | A |

## Notes

- 3 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 0 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
