# Review: 135yshr/meow

- Review id: `135yshr__meow-20261205120523`
- Created: 2026-12-05T12:05:23.952Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `8936cf987a58` | Claude Code · claude-opus-4-7 | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 1.1% | 0.0% | — | A |
| `ab91f254d447` | Claude Code · claude-opus-4-6[1m] | 1 | 1 | unknown (0/1 priced) | 62.5% | 0.0% | 0.0% | 0.0% | — | A |
| `d358ae17c46f` | Claude Code · claude-opus-4-7[1m] | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 1.1% | 0.0% | — | A |
| `e9b48cc262bb` | Claude Code · claude-opus-4-6 | 13 | 13 | unknown (0/13 priced) | 73.8% | 0.0% | 7.6% | 0.0% | — | A |

## Notes

- 10 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 26 sessions have no price (unknown model, or a price that depends on prompt size)
- 10 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
