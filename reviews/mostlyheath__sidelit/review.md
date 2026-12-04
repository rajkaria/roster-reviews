# Review: mostlyheath/sidelit

- Review id: `mostlyheath__sidelit-20261204042528`
- Created: 2026-12-04T04:25:28.399Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1e8d475a1bb7` | Claude Code · claude-opus-5-5 (rules a62138) | 1 | 1 | $2.15 | 96.6% | 0.0% | 0.0% | 0.0% | $2.23 | A |
| `376c1d3a7a4d` | Claude Code · claude-opus-5-5 (rules b8e9ef) | 1 | 1 | $24.10 | 86.8% | 0.0% | 1.4% | 0.0% | $27.77 | A |
| `81bdde5bb22f` | Pi · gpt-6-astra (rules unknown) | 1 | 1 | $3.14 | 86.6% | 0.0% | 0.3% | 0.0% | $3.63 | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `f72833c4a72f` | Pi · gpt-6-astra (rules unknown) | 2 | 2 | $11.85 | 83.5% | 0.0% | 1.4% | 0.0% | $7.10 | A |

## Notes

- 0 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 1 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
