# Review: orin-dx/wisp

- Review id: `orin-dx__wisp-20261220092919`
- Created: 2026-12-20T09:29:19.418Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `3c50505db2ea` | Claude Code · claude-fable-5-1 | 1 | 1 | unknown (0/1 priced) | 99.2% | 0.0% | 3.1% | 0.0% | — | A |
| `c66b66662588` | Claude Code · claude-sonnet-5-5 | 1 | 0 | $11.12 | too young | too young | too young | 0.0% | — | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 1 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
