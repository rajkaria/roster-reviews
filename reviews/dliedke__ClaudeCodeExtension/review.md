# Review: dliedke/ClaudeCodeExtension

- Review id: `dliedke__ClaudeCodeExtension-20261205120522`
- Created: 2026-12-05T12:05:22.805Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `suspect`
- Suspect: c21942e249ae

Setup c21942e249ae is flagged. Comparing sessions of the same difficulty tercile, its bad outcomes (reverted, or more than 30% of its lines reworked by a human) have odds 9.08 times the other setups' (95% CI 1.22 to 67.43, p 0.0316). This is observational evidence, not proof.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `14190b0359e6` | Claude Code · claude-opus-5-5 (rules 986646) | 2 | 2 | $4.54 | 87.0% | 0.0% | 0.9% | 50.0% | $2.61 | A |
| `1a1d47e1a4b7` | Claude Code · claude-opus-5-5 (rules efbc66) | 2 | 2 | $1.33 | 75.5% | 0.0% | 0.0% | 50.0% | $0.88 | A |
| `1bb6b2827c6a` | Claude Code · claude-opus-5-5 (rules 310cf4) | 11 | 10 | $16.38 | 90.7% | 0.0% | 0.7% | 45.5% | $1.75 | A |
| `85dc97fef881` | Claude Code · claude-haiku-5-5 | 1 | 1 | ≥ $0.01 | 93.7% | 0.0% | 0.0% | 100.0% | $0.01 | A |
| `c21942e249ae` | Claude Code · claude-opus-5-5 (rules b8008c) | 11 | 11 | $14.07 | 64.8% | 45.5% | 0.9% | 54.5% | $1.97 | A |
| `cd35caef5612` | Claude Code · claude-opus-5-5 (rules d76982) | 1 | 0 | $1.02 | too young | too young | too young | 100.0% | — | A |
| `d81809abbaa8` | Claude Code · claude-opus-5-5 (rules b2b202) | 2 | 0 | $3.97 | too young | too young | too young | 0.0% | — | A |

## Notes

- 4 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 0 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: difficulty-matched odds ratio 9.08 (p 0.0316) for c21942e249ae vs the rest
