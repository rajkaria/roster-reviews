# Review: basher83/Omni-Scale

- Review id: `basher83__Omni-Scale-20270102103037`
- Created: 2027-01-02T10:30:37.785Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 1 | 1 | $13.28 | 100.0% | 0.0% | 0.0% | 0.0% | $13.28 | A |
| `3d09a20eb142` | Pi · claude-opus-5-5 | 1 | 1 | $0.25 | 100.0% | 0.0% | 0.0% | 0.0% | $0.25 | A |
| `a46f6e49a98b` | Claude Code · claude-fable-5 | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `b634b5401c4f` | Claude Code · claude-opus-5-6 | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |

## Notes

- 2 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 3 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
