# Review: learner-enthusiast/Newsly

- Review id: `learner-enthusiast__Newsly-20261231110705`
- Created: 2026-12-31T11:07:05.682Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `5f1562a7caa6` | Claude Code · claude-opus-5-6 (rules 2b0c54) | 3 | 3 | unknown (0/3 priced) | 64.2% | 0.0% | 0.0% | 0.0% | — | A |
| `68eb51fdd26d` | Claude Code · claude-opus-5-6 (rules 6adf1d) | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `7e0ac0620981` | Claude Code · claude-opus-5-5 | 2 | 2 | $21.43 | 50.0% | 0.0% | 0.0% | 0.0% | $21.45 | A |
| `cb5d825e8533` | Cursor · cursor-grok-4.6-medium | 1 | 1 | unknown (0/1 priced) | 0.0% | 0.0% | 0.0% | 0.0% | — | A |
| `f7d80288f612` | Cursor · composer-2.5 | 1 | 1 | unknown (0/1 priced) | 94.2% | 0.0% | 0.0% | 0.0% | — | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 6 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
