# Review: ernlang/ern

- Review id: `ernlang__ern-20261213175430`
- Created: 2026-12-13T17:54:30.558Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `75a0357edf5b` | Claude Code · claude-sonnet-5-5 | 1 | 0 | $0.00 | too young | too young | too young | 0.0% | — | A |
| `da4c721555cf` | Claude Code · claude-opus-5-5 | 5 | 0 | $417.94 | too young | too young | too young | 0.0% | — | A |
| `f91605ca8f2c` | Claude Code · claude-fable-5-1 | 1 | 1 | unknown (0/1 priced) | 0.0% | 100.0% | 100.0% | 0.0% | — | A |
| `ff8009d05c01` | Claude Code · claude-fable-5-2 | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 0.0% | — | A |

## Notes

- 8 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 3 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
