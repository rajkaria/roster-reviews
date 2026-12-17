# Review: entireio/entire-rsl

- Review id: `entireio__entire-rsl-20261217095825`
- Created: 2026-12-17T09:58:25.126Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 3 | 0 | $3.27 | too young | too young | too young | 0.0% | — | A |
| `764f583291a5` | Claude Code · claude-opus-5-5 (rules unknown) | 1 | 1 | $47.63 | 100.0% | 0.0% | 0.0% | 0.0% | $47.63 | A |
| `ea3267cba759` | Claude Code · claude-opus-5-5 (rules 80d159) | 10 | 9 | $26.50 | 83.2% | 11.1% | 24.4% | 10.0% | $3.46 | A |
| `ef0ef4e7f721` | Claude Code · claude-opus-5-5 (rules 1b7221) | 2 | 2 | $1.77 | 97.3% | 0.0% | 5.4% | 0.0% | $0.91 | A |

## Notes

- 4 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 0 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
