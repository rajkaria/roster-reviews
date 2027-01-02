# Review: agent-federation/uia

- Review id: `agent-federation__uia-20270102103029`
- Created: 2027-01-02T10:30:29.491Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `892ecf68a4b5` | OpenCode · deepseek-v4.1-flash (rules unknown) | 1 | 1 | unknown (0/1 priced) | 99.8% | 0.0% | 0.0% | 0.0% | — | A |
| `d9d62bb5ec7b` | OpenCode · beam-free | 1 | 1 | unknown (0/1 priced) | 36.0% | 0.0% | 26.0% | 0.0% | — | A |
| `dc2ba340f4ed` | OpenCode · deepseek-v4.1-flash (rules unknown) | 3 | 3 | unknown (0/3 priced) | 95.8% | 0.0% | 0.7% | 0.0% | — | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 6 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
