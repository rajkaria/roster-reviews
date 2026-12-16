# Review: anudeep-bonagiri/commitcourt

- Review id: `anudeep-bonagiri__commitcourt-20261216142958`
- Created: 2026-12-16T14:29:58.121Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 4 | 0 | $16.66 | too young | too young | too young | 50.0% | — | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 | 10 | 0 | unknown (0/10 priced) | too young | too young | too young | 10.0% | — | A |

## Notes

- 14 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 10 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
