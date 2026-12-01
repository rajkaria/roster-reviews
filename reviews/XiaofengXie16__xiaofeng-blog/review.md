# Review: XiaofengXie16/xiaofeng-blog

- Review id: `XiaofengXie16__xiaofeng-blog-20261201211656`
- Created: 2026-12-01T21:16:56.110Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 1 | 0 | $0.15 | too young | too young | too young | 100.0% | — | A |
| `23f30466af04` | Claude Code · claude-opus-5 (rules unknown) | 4 | 4 | unknown (0/4 priced) | 63.1% | 75.0% | 58.4% | 0.0% | — | A |
| `3b973f08e1d0` | Claude Code · claude-opus-5 (rules unknown) | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |

## Notes

- 10 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 14 sessions have no price (unknown model, or a price that depends on prompt size)
- 9 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
