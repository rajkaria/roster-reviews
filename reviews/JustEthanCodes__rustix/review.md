# Review: JustEthanCodes/rustix

- Review id: `JustEthanCodes__rustix-20261205120523`
- Created: 2026-12-05T12:05:23.227Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `487c3712ff83` | Zed · unknown | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.7% | 0.0% | — | A |
| `4e4c3bd1afe5` | OpenCode · inkling-2-small-free | 1 | 1 | unknown (0/1 priced) | 4.8% | 100.0% | 50.7% | 0.0% | — | A |
| `66c101991bbb` | OpenCode · beam-free (rules unknown) | 1 | 1 | unknown (0/1 priced) | 100.0% | 100.0% | 100.0% | 0.0% | — | A |
| `87db64f46e8a` | Devin · swe-2-flash-medium | 3 | 0 | unknown (0/3 priced) | too young | too young | too young | 33.3% | — | A |
| `da09f2ca076d` | OpenCode · beam-free (rules unknown) | 1 | 1 | unknown (0/1 priced) | 79.1% | 0.0% | 0.0% | 0.0% | — | A |

## Notes

- 3 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 7 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
