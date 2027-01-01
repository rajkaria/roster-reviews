# Review: bajor/unpolar-inference

- Review id: `bajor__unpolar-inference-20270101111444`
- Created: 2027-01-01T11:14:44.060Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `2425e6bca244` | Claude Code · claude-opus-5-5 (rules 5a8be6) | 1 | 0 | $0.56 | too young | too young | too young | 0.0% | — | A |
| `452fd3f1c567` | Antigravity · claude-opus-5-5-medium (rules unknown) | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 100.0% | — | A |
| `4f7939a550a6` | Claude Code · claude-opus-5-5 (rules cfe922) | 1 | 0 | $0.30 | too young | too young | too young | 100.0% | — | A |
| `81bc7d8bd021` | Antigravity · gemini-4-neon-medium | 2 | 2 | unknown (0/2 priced) | 85.5% | 0.0% | 0.5% | 100.0% | — | A |
| `d90250966b97` | Antigravity · claude-opus-5-5-medium (rules unknown) | 3 | 3 | unknown (0/3 priced) | 82.3% | 0.0% | 11.9% | 100.0% | — | A |

## Notes

- 4 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 7 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
