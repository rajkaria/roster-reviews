# Review: Pine-Island-Food-Pantry-Site/main-website

- Review id: `Pine-Island-Food-Pantry-Site__main-website-20261223101427`
- Created: 2026-12-23T10:14:27.059Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `31d8692c51ce` | Claude Code · claude-opus-4-7 | 1 | 1 | unknown (0/1 priced) | 0.0% | 100.0% | 100.0% | 0.0% | — | A |
| `337860311ccc` | Claude Code · claude-opus-5-6 | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `4a2d21b89599` | Claude Code · claude-opus-5-5 (rules 174c28) | 1 | 1 | $5.52 | 100.0% | 0.0% | 0.0% | 0.0% | $5.52 | A |
| `bf3cc74f2e1b` | Claude Code · claude-haiku-5-5 | 1 | 1 | ≥ $0.15 | 40.0% | 100.0% | 60.0% | 0.0% | $0.36 | A |
| `da882f5e81b4` | Claude Code · claude-sonnet-5-5 | 1 | 0 | $0.22 | too young | too young | too young | 0.0% | — | A |
| `fcf8c1ee63fc` | Claude Code · claude-opus-5-5 (rules 7f3067) | 4 | 2 | $2.53 | 72.9% | 50.0% | 45.3% | 0.0% | $0.76 | A |

## Notes

- 5 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 3 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
