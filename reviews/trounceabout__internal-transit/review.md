# Review: trounceabout/internal-transit

- Review id: `trounceabout__internal-transit-20261130135052`
- Created: 2026-11-30T13:50:52.613Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `94304fba8bc8` | Claude Code · claude-sonnet-5-5 | 9 | 0 | $101.97 | too young | too young | too young | 11.1% | — | A |

## Notes

- 30 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 21 sessions have no price (unknown model, or a price that depends on prompt size)
- 21 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
