# Review: william-coronado/syncd

- Review id: `william-coronado__syncd-20261214192744`
- Created: 2026-12-14T19:27:44.310Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 5 | 4 | $64.49 | 81.4% | 0.0% | 1.2% | 0.0% | $7.63 | A |
| `23cee3249310` | Codex · gpt-6.3-astra | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 | 1 | 1 | unknown (0/1 priced) | 99.8% | 0.0% | 0.4% | 0.0% | — | A |
| `c66b66662588` | Claude Code · claude-sonnet-5-5 | 3 | 0 | $17.30 | too young | too young | too young | 33.3% | — | A |

## Notes

- 5 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 2 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
