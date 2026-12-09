# Review: maximilianharr/mine

- Review id: `maximilianharr__mine-20261209165411`
- Created: 2026-12-09T16:54:11.324Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `suspect`
- Suspect: 057d7b99dfc3

Setup 057d7b99dfc3 is flagged. Comparing sessions of the same difficulty tercile, its bad outcomes (reverted, or more than 30% of its lines reworked by a human) have odds 34.27 times the other setups' (95% CI 1.65 to 712.66, p 0.0179). This is observational evidence, not proof.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `057d7b99dfc3` | Claude Code · claude-opus-5 (rules unknown) | 17 | 17 | unknown (0/17 priced) | 49.0% | 58.8% | 0.0% | 11.8% | — | A |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 | 15 | 14 | $43.31 | 88.9% | 7.1% | 0.0% | 0.0% | $3.31 | A |
| `3304daa5678d` | Claude Code · claude-opus-5 (rules e3b0c4) | 1 | 1 | unknown (0/1 priced) | 75.0% | 0.0% | 0.0% | 0.0% | — | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 18 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: difficulty-matched odds ratio 34.27 (p 0.0179) for 057d7b99dfc3 vs the rest
