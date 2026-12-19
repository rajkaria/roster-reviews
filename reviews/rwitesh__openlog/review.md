# Review: rwitesh/openlog

- Review id: `rwitesh__openlog-20261219092015`
- Created: 2026-12-19T09:20:15.227Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 17 | 14 | $157.07 | 56.1% | 7.1% | 9.2% | 5.9% | $18.07 | A |
| `2355281d0421` | Claude Code · claude-opus-5-5 (rules da248c) | 3 | 3 | $13.51 | 67.1% | 33.3% | 33.8% | 0.0% | $6.71 | A |
| `36778026d732` | Pi · kimi-k3 | 1 | 1 | unknown (0/1 priced) | 92.0% | 0.0% | 15.6% | 0.0% | — | A |

## Notes

- 5 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 3 sessions have no price (unknown model, or a price that depends on prompt size)
- 2 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
