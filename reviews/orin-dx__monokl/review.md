# Review: orin-dx/monokl

- Review id: `orin-dx__monokl-20270101111438`
- Created: 2027-01-01T11:14:38.527Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0c0d6f847398` | Claude Code · claude-sonnet-5 | 1 | 1 | unknown (0/1 priced) | 25.6% | 0.0% | 0.0% | 0.0% | — | A |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 1 | 1 | $5.85 | 88.5% | 0.0% | 0.0% | 0.0% | $6.61 | A |
| `dbae669f990a` | Claude Code · claude-opus-5-5 (rules 85d287) | 1 | 1 | $17.37 | 100.0% | 0.0% | 0.0% | 0.0% | $17.37 | A |

## Notes

- 64 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 65 sessions have no price (unknown model, or a price that depends on prompt size)
- 64 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
