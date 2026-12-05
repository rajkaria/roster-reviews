# Review: maximilianharr/mine

- Review id: `maximilianharr__mine-20261205120527`
- Created: 2026-12-05T12:05:27.924Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `suspect`
- Suspect: 057d7b99dfc3

Setup 057d7b99dfc3 is flagged. Comparing sessions of the same difficulty tercile, its bad outcomes (reverted, or more than 30% of its lines reworked by a human) have odds 24.90 times the other setups' (95% CI 1.22 to 507.05, p 0.0484). This is observational evidence, not proof.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `057d7b99dfc3` | Claude Code · claude-opus-5 (rules unknown) | 17 | 17 | unknown (0/17 priced) | 49.0% | 58.8% | 0.0% | 11.8% | — | A |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 12 | 11 | $40.05 | 88.4% | 9.1% | 0.0% | 0.0% | $3.95 | A |
| `3304daa5678d` | Claude Code · claude-opus-5 (rules e3b0c4) | 1 | 1 | unknown (0/1 priced) | 75.0% | 0.0% | 0.0% | 0.0% | — | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 18 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: difficulty-matched odds ratio 24.90 (p 0.0484) for 057d7b99dfc3 vs the rest
