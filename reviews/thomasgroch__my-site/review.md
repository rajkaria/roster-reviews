# Review: thomasgroch/my-site

- Review id: `thomasgroch__my-site-20261201211640`
- Created: 2026-12-01T21:16:40.433Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `4e004159947d` | OpenCode · auto:smart | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `518d4e106433` | Claude Code · claude-opus-5-5 | 6 | 4 | $13.42 | 86.6% | 0.0% | 0.0% | 0.0% | $3.54 | A |
| `7ed05fff0dc3` | OpenCode · auto | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `8b365889eb5e` | OpenCode · auto:fast | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 50.0% | — | A |
| `954ccb72f844` | OpenCode · qwen3.8-27b | 7 | 7 | unknown (0/7 priced) | 84.2% | 0.0% | 0.0% | 85.7% | — | A |

## Notes

- 10 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 12 sessions have no price (unknown model, or a price that depends on prompt size)
- 5 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
