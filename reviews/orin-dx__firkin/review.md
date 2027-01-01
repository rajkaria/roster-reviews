# Review: orin-dx/firkin

- Review id: `orin-dx__firkin-20270101111438`
- Created: 2027-01-01T11:14:38.162Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `027750b78fa2` | Antigravity · unknown | 1 | 1 | unknown (0/1 priced) | 61.9% | 0.0% | 36.3% | 0.0% | — | A |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 1 | 1 | $102.40 | 0.0% | 0.0% | 0.9% | 0.0% | — | A |
| `807e5acf7ec9` | Antigravity · gemini-4-neon-high (rules unknown) | 1 | 1 | unknown (0/1 priced) | 39.7% | 100.0% | 65.8% | 0.0% | — | A |
| `9e62697fb055` | Antigravity · gemini-4-neon-high (rules unknown) | 6 | 6 | unknown (0/6 priced) | 62.5% | 16.7% | 28.6% | 0.0% | — | A |

## Notes

- 8 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 16 sessions have no price (unknown model, or a price that depends on prompt size)
- 8 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
