# Review: bajor/unpolar

- Review id: `bajor__unpolar-20261230105202`
- Created: 2026-12-30T10:52:02.521Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `06db4ad34dcc` | Claude Code · claude-opus-5-5 (rules 3de3e3) | 1 | 1 | $1.98 | 66.2% | 0.0% | 15.0% | 100.0% | $2.99 | A |
| `381dc6f8c3ff` | Claude Code · claude-opus-5-5 (rules 654773) | 1 | 1 | $3.79 | 0.0% | 0.0% | 0.0% | 100.0% | — | A |
| `44803b0a03f5` | Claude Code · claude-opus-5-5 (rules a332e1) | 2 | 0 | $1.95 | too young | too young | too young | 0.0% | — | A |
| `521ab5bbe1c5` | Antigravity · gemini-4-neon-medium | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 100.0% | — | A |
| `c493fad2bb15` | Claude Code · claude-opus-5-5 (rules 7f5da0) | 2 | 2 | $5.23 | 82.8% | 0.0% | 0.1% | 100.0% | $3.16 | A |
| `c7468754c624` | Claude Code · claude-opus-5-5 (rules 6a7d05) | 1 | 1 | $0.00 | 96.0% | 0.0% | 0.4% | 100.0% | $0.00 | A |
| `e5d58d325c03` | Claude Code · claude-opus-5-5 (rules 6851ad) | 2 | 1 | $0.66 | 88.8% | 0.0% | 11.1% | 100.0% | $0.38 | A |

## Notes

- 4 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 1 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
