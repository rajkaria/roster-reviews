# Review: basher83/tailnet-microservices

- Review id: `basher83__tailnet-microservices-20270102103021`
- Created: 2027-01-02T10:30:21.143Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0adce50c1119` | Antigravity · gemini-4-neon-medium | 2 | 2 | unknown (0/2 priced) | 97.7% | 0.0% | 0.0% | 50.0% | — | A |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 10 | 7 | $50.37 | 74.4% | 0.0% | 0.2% | 0.0% | $8.38 | A |
| `1911f8b66fdf` | Pi · gpt-5.6-terra | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 100.0% | — | A |
| `195a92a99f1f` | Claude Code · unknown | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `1f00a275fa9c` | Claude Code · claude-opus-5-6 (rules e3b0c4) | 8 | 2 | unknown (0/8 priced) | 100.0% | 0.0% | 1.6% | 12.5% | — | A |
| `2be35fd8b796` | Pi · claude-sonnet-5 | 4 | 4 | unknown (0/4 priced) | 71.9% | 0.0% | 0.0% | 100.0% | — | A |
| `2d970e980093` | Claude Code · claude-opus-4-8[1m] | 2 | 2 | unknown (0/2 priced) | 91.7% | 0.0% | 7.7% | 0.0% | — | A |
| `37615a0522f2` | Copilot CLI · claude-opus-5-5 (rules unknown) | 1 | 1 | $9.86 | 97.2% | 0.0% | 0.0% | 0.0% | $10.14 | A |
| `4723f3b2575d` | Antigravity · gemini-4-carbon-medium | 2 | 2 | unknown (0/2 priced) | 97.6% | 0.0% | 0.0% | 0.0% | — | A |
| `4c2041aa2c7e` | Claude Code · claude-opus-4-6 | 5 | 5 | unknown (0/5 priced) | 72.3% | 0.0% | 0.0% | 60.0% | — | A |
| `5b4ebee9f363` | Pi · claude-haiku-5-5 | 1 | 1 | $0.00 | 100.0% | 0.0% | 0.0% | 100.0% | $0.00 | A |
| `600bf6c9fb71` | Claude Code · claude-sonnet-5-5 | 1 | 0 | $0.14 | too young | too young | too young | 100.0% | — | A |
| `68a0ae4a1e1b` | Claude Code · claude-fable-5-1 | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `70aa0ba5d329` | Claude Code · claude-opus-5-5 (rules 7c7b56) | 2 | 1 | $3.62 | 100.0% | 0.0% | 0.0% | 50.0% | $3.17 | A |
| `869fd8495cd7` | Pi · claude-fable-5-1 | 3 | 3 | unknown (0/3 priced) | 71.9% | 0.0% | 0.0% | 100.0% | — | A |
| `a000fcb58224` | Claude Code · claude-opus-5-5 (rules 0c0da1) | 1 | 1 | $3.19 | 100.0% | 0.0% | 0.0% | 0.0% | $3.19 | A |
| `a46f6e49a98b` | Claude Code · claude-fable-5 | 1 | 1 | unknown (0/1 priced) | 93.1% | 0.0% | 0.0% | 0.0% | — | A |
| `a55a65542284` | Pi · claude-haiku-4-5 | 3 | 3 | unknown (0/3 priced) | 71.9% | 0.0% | 0.0% | 100.0% | — | A |
| `b12a1729d15b` | Copilot CLI · claude-opus-5-5 (rules unknown) | 5 | 5 | $17.59 | 44.6% | 0.0% | 0.0% | 0.0% | $7.88 | A |
| `b634b5401c4f` | Claude Code · claude-opus-5-6 (rules unknown) | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 100.0% | — | A |
| `c7aee3d404c3` | Pi · gpt-5.6-sol | 1 | 1 | unknown (0/1 priced) | 78.9% | 0.0% | 0.0% | 0.0% | — | A |
| `dd181b54c737` | Copilot CLI · claude-opus-5-5 (rules unknown) | 1 | 1 | $1.68 | 72.4% | 0.0% | 0.9% | 0.0% | $2.32 | A |

## Notes

- 21 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 40 sessions have no price (unknown model, or a price that depends on prompt size)
- 9 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
