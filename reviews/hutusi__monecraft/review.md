# Review: hutusi/monecraft

- Review id: `hutusi__monecraft-20261225104159`
- Created: 2026-12-25T10:41:59.659Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0141f1f8573a` | Claude Code · claude-sonnet-5 | 2 | 2 | unknown (0/2 priced) | 82.0% | 0.0% | 18.0% | 0.0% | — | A |
| `3304d2304b55` | Claude Code · claude-opus-4-8 | 9 | 9 | unknown (0/9 priced) | 83.1% | 0.0% | 5.8% | 0.0% | — | A |
| `3b62ba0244e6` | Claude Code · claude-opus-5-6 | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `8576805d6780` | Claude Code · claude-opus-4-8[1m] | 13 | 13 | unknown (0/13 priced) | 84.6% | 0.0% | 16.2% | 0.0% | — | A |
| `ccef3c38d030` | Claude Code · claude-fable-5 | 18 | 16 | unknown (0/18 priced) | 82.0% | 0.0% | 9.9% | 0.0% | — | A |

## Notes

- 3 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 43 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
