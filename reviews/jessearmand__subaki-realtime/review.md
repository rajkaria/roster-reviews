# Review: jessearmand/subaki-realtime

- Review id: `jessearmand__subaki-realtime-20261213175430`
- Created: 2026-12-13T17:54:30.686Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `05e642c9f6f2` | Claude Code · claude-opus-5-5 (rules 5f13d3) | 1 | 1 | $9.48 | 98.8% | 0.0% | 1.6% | 0.0% | $9.60 | A |
| `219f6cd3e32b` | Claude Code · claude-opus-5-5 (rules 760a8c) | 1 | 1 | $4.23 | 50.0% | 0.0% | 0.0% | 0.0% | $8.46 | A |
| `23515646803f` | Claude Code · claude-opus-5-5 (rules 9bc1d8) | 1 | 1 | $0.18 | 100.0% | 0.0% | 0.0% | 0.0% | $0.18 | A |
| `66ef0cbd8f01` | Claude Code · claude-fable-5-1 | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 0.0% | — | A |
| `6d26d0e44c5d` | Claude Code · claude-opus-5-5 (rules d51da5) | 1 | 1 | $0.13 | 78.1% | 0.0% | 11.6% | 0.0% | $0.17 | A |
| `9a8fb6675dc5` | Claude Code · claude-fable-5 | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 0.0% | — | A |
| `bc9e9d69edf7` | Claude Code · claude-fable-5-2 (rules 4a4b60) | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 50.0% | — | A |
| `d5ec15499cce` | Claude Code · claude-opus-5-5 (rules 3c1580) | 1 | 1 | $12.88 | 87.3% | 0.0% | 0.9% | 0.0% | $14.76 | A |
| `da3ab65ccea7` | Claude Code · claude-opus-5-5 (rules 35aa13) | 1 | 1 | $11.58 | 86.8% | 0.0% | 6.9% | 0.0% | $13.35 | A |
| `f2b672030c50` | Claude Code · claude-fable-5-2 (rules 9831cc) | 1 | 1 | unknown (0/1 priced) | 23.8% | 100.0% | 76.3% | 0.0% | — | A |
| `f83c958644e4` | Claude Code · claude-opus-5-5 (rules 6ebba2) | 1 | 1 | $15.99 | 97.9% | 0.0% | 1.8% | 0.0% | $16.34 | A |

## Notes

- 18 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 19 sessions have no price (unknown model, or a price that depends on prompt size)
- 12 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
