# Review: elviskahoro/mojo-tui

- Review id: `elviskahoro__mojo-tui-20261218094353`
- Created: 2026-12-18T09:43:53.374Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0ed56a30f37c` | Claude Code · claude-sonnet-5-5 (rules b0d6f4) | 1 | 1 | $0.30 | 0.0% | 0.0% | 0.0% | 0.0% | — | A |
| `46f65ade0cac` | Claude Code · claude-haiku-4-5-20251001 (rules 207494) | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.3% | 0.0% | — | A |
| `49139388240c` | Pi · accounts/fireworks/routers/glm-5p3-fast (rules unknown) | 37 | 37 | unknown (0/37 priced) | 74.8% | 0.0% | 0.0% | 75.7% | — | A |
| `6596118f3306` | Pi · accounts/fireworks/routers/glm-5p3-fast (rules unknown) | 1 | 1 | unknown (0/1 priced) | 0.0% | 0.0% | 0.0% | 0.0% | — | A |
| `7cf8b57c3691` | Pi · accounts/fireworks/routers/glm-5p3-fast (rules unknown) | 2 | 2 | unknown (0/2 priced) | 0.0% | 0.0% | 0.0% | 100.0% | — | A |
| `87e05436c11b` | Claude Code · claude-sonnet-5-5 (rules f70b93) | 2 | 2 | $0.66 | 0.0% | 0.0% | 0.0% | 50.0% | — | A |
| `8f888535ce0d` | Pi · accounts/fireworks/routers/glm-5p3-fast (rules unknown) | 3 | 3 | unknown (0/3 priced) | 33.1% | 0.0% | 0.0% | 100.0% | — | A |
| `90edd71ee0df` | Claude Code · claude-haiku-4-5-20251001 (rules 51fca8) | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 100.0% | — | A |
| `b5c7141db331` | Claude Code · claude-sonnet-5-5 (rules 3e59a0) | 15 | 15 | $14.14 | 13.3% | 0.0% | 0.0% | 13.3% | $7.12 | A |
| `bc46aec6f3d6` | Claude Code · claude-sonnet-5-5 (rules 207494) | 4 | 4 | $0.92 | 43.3% | 0.0% | 0.0% | 0.0% | $0.53 | A |
| `be640b4bb931` | Claude Code · claude-sonnet-5-5 (rules 140164) | 4 | 4 | $171.66 | 48.5% | 0.0% | 0.0% | 0.0% | $88.39 | A |
| `c66b66662588` | Claude Code · claude-sonnet-5-5 (rules e3b0c4) | 1 | 0 | $0.08 | too young | too young | too young | 100.0% | — | A |

## Notes

- 10 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 54 sessions have no price (unknown model, or a price that depends on prompt size)
- 9 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
