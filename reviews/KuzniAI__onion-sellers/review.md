# Review: KuzniAI/onion-sellers

- Review id: `KuzniAI__onion-sellers-20261203022748`
- Created: 2026-12-03T02:27:48.588Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 8 | 3 | $6.46 | 100.0% | 0.0% | 0.0% | 25.0% | $0.75 | A |
| `4388cdcf3222` | Claude Code · claude-opus-5-5 (rules 2de0df) | 4 | 2 | $3.04 | 45.2% | 0.0% | 0.0% | 25.0% | $1.35 | A |
| `8eb1b5f294bc` | Claude Code · claude-sonnet-5 (rules unknown) | 4 | 4 | unknown (0/4 priced) | 42.9% | 25.0% | 0.0% | 75.0% | — | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `b734ed3ddd97` | Claude Code · claude-sonnet-5 (rules unknown) | 5 | 5 | unknown (0/5 priced) | 83.0% | 20.0% | 0.0% | 40.0% | — | A |
| `c66b66662588` | Claude Code · claude-sonnet-5-5 | 3 | 3 | $1.18 | 89.0% | 0.0% | 1.4% | 0.0% | $0.44 | A |
| `c904f216add7` | Claude Code · claude-sonnet-5 (rules unknown) | 3 | 3 | unknown (0/3 priced) | 11.4% | 33.3% | 2.6% | 0.0% | — | A |

## Notes

- 13 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 18 sessions have no price (unknown model, or a price that depends on prompt size)
- 5 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
