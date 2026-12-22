# Review: basher83/mothership-gitops

- Review id: `basher83__mothership-gitops-20261222102354`
- Created: 2026-12-22T10:23:54.588Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 9 | 6 | $32.66 | 83.3% | 0.0% | 0.0% | 11.1% | $5.84 | A |
| `1f00a275fa9c` | Claude Code · claude-opus-5-6 (rules e3b0c4) | 3 | 0 | unknown (0/3 priced) | too young | too young | too young | 0.0% | — | A |
| `6f06b406f813` | Codex · gpt-6.1-sol | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `8a9c8f4738c1` | Claude Code · claude-opus-5-5 (rules 24c050) | 1 | 1 | $1.51 | 0.0% | 100.0% | 0.0% | 0.0% | — | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 | 1 | 1 | unknown (0/1 priced) | 2.2% | 0.0% | 0.0% | 0.0% | — | A |
| `b634b5401c4f` | Claude Code · claude-opus-5-6 (rules unknown) | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 100.0% | — | A |
| `ea17200c83a3` | Pi · claude-opus-5-5 | 1 | 1 | $1.90 | 96.2% | 0.0% | 0.0% | 0.0% | $1.97 | A |
| `f30a8fb79354` | Codex · gpt-5.6-sol | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |

## Notes

- 8 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 8 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
