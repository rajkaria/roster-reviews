# Review: ashtom/react-split-flap-display

- Review id: `ashtom__react-split-flap-display-20261231110711`
- Created: 2026-12-31T11:07:11.507Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `3152ffc21340` | Claude Code · claude-fable-5 | 2 | 2 | unknown (0/2 priced) | 87.9% | 0.0% | 5.5% | 100.0% | — | A |
| `5b2b1e537406` | Codex · gpt-5.5 | 2 | 2 | unknown (0/2 priced) | 43.1% | 0.0% | 17.5% | 50.0% | — | A |
| `66782996cb81` | Codex · gpt-6.3-astra | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 0.0% | — | A |
| `6b468a41bf53` | Claude Code · claude-opus-4-8[1m] | 4 | 4 | unknown (0/4 priced) | 55.8% | 50.0% | 9.0% | 25.0% | — | A |

## Notes

- 2 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 10 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
