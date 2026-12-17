# Review: dliedke/ClaudeCodeExtension

- Review id: `dliedke__ClaudeCodeExtension-20261217095834`
- Created: 2026-12-17T09:58:34.549Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0542bd17d394` | Claude Code · claude-opus-5-5 (rules e0fd3b) | 2 | 2 | $2.90 | 98.8% | 0.0% | 1.1% | 100.0% | $1.47 | A |
| `14190b0359e6` | Claude Code · claude-opus-5-5 (rules 986646) | 2 | 2 | $4.54 | 87.0% | 0.0% | 0.9% | 50.0% | $2.61 | A |
| `1a1d47e1a4b7` | Claude Code · claude-opus-5-5 (rules efbc66) | 2 | 2 | $1.33 | 75.5% | 0.0% | 0.0% | 50.0% | $0.88 | A |
| `1bb6b2827c6a` | Claude Code · claude-opus-5-5 (rules 310cf4) | 11 | 11 | $16.38 | 87.0% | 9.1% | 0.8% | 45.5% | $1.71 | A |
| `279da516c65e` | Claude Code · claude-opus-5-5 (rules 9240c3) | 1 | 0 | $0.42 | too young | too young | too young | 100.0% | — | A |
| `47442f715fbe` | Claude Code · claude-opus-5-5 (rules 9ca116) | 1 | 1 | $2.89 | 92.0% | 0.0% | 0.7% | 0.0% | $3.14 | A |
| `71fffb6e1421` | Claude Code · claude-opus-5-5 (rules 4dba06) | 1 | 1 | $2.14 | 93.2% | 0.0% | 0.0% | 0.0% | $2.30 | A |
| `85dc97fef881` | Claude Code · claude-haiku-5-5 | 1 | 1 | ≥ $0.01 | 93.7% | 0.0% | 0.0% | 100.0% | $0.01 | A |
| `b0513c50eb46` | Claude Code · claude-opus-5-5 (rules 7783bf) | 1 | 1 | $1.04 | 50.0% | 100.0% | 50.0% | 100.0% | $2.09 | A |
| `c21942e249ae` | Claude Code · claude-opus-5-5 (rules b8008c) | 11 | 11 | $14.07 | 64.8% | 45.5% | 0.9% | 54.5% | $1.97 | A |
| `cd35caef5612` | Claude Code · claude-opus-5-5 (rules d76982) | 2 | 2 | $1.74 | 97.0% | 0.0% | 5.6% | 100.0% | $0.90 | A |
| `d81809abbaa8` | Claude Code · claude-opus-5-5 (rules b2b202) | 2 | 2 | $3.97 | 87.8% | 0.0% | 0.0% | 0.0% | $2.26 | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 0 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
