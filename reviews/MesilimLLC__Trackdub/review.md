# Review: MesilimLLC/Trackdub

- Review id: `MesilimLLC__Trackdub-20261226100933`
- Created: 2026-12-26T10:09:33.119Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1d624b1f8515` | Codex · gpt-6.2-sol | 1 | 1 | unknown (0/1 priced) | 98.0% | 0.0% | 0.0% | 0.0% | — | A |
| `1f00a275fa9c` | Claude Code · claude-opus-5-6 | 6 | 6 | unknown (0/6 priced) | 95.8% | 0.0% | 1.1% | 16.7% | — | A |
| `60bf2bf9ba73` | Codex · gpt-6.1-terra | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `6a0b4d0a8ddf` | Codex · gpt-6-luna | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `ccb50db944c3` | Claude Code · claude-sonnet-5-6 | 25 | 21 | unknown (0/25 priced) | 87.1% | 0.0% | 2.0% | 8.0% | — | A |
| `e9f518e72d31` | Codex · nexus/auto | 2 | 2 | unknown (0/2 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `f9a5f8dd5f34` | Claude Code · claude-haiku-5-5 | 2 | 2 | ≥ $0.56 | 100.0% | 0.0% | 0.0% | 0.0% | $0.28 | A |

## Notes

- 5 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 36 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
