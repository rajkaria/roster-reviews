# Review: MesilimLLC/Trackdub

- Review id: `MesilimLLC__Trackdub-20261228114120`
- Created: 2026-12-28T11:41:20.222Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1d624b1f8515` | Codex · gpt-6.2-sol | 1 | 1 | unknown (0/1 priced) | 98.0% | 0.0% | 0.0% | 0.0% | — | A |
| `1f00a275fa9c` | Claude Code · claude-opus-5-6 | 7 | 6 | unknown (0/7 priced) | 94.2% | 0.0% | 1.1% | 14.3% | — | A |
| `60bf2bf9ba73` | Codex · gpt-6.1-terra (rules unknown) | 2 | 2 | unknown (0/2 priced) | 97.4% | 0.0% | 0.2% | 0.0% | — | A |
| `6a0b4d0a8ddf` | Codex · gpt-6-luna | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `ccb50db944c3` | Claude Code · claude-sonnet-5-6 | 26 | 25 | unknown (0/26 priced) | 88.3% | 0.0% | 2.3% | 7.7% | — | A |
| `e9f518e72d31` | Codex · nexus/auto | 2 | 2 | unknown (0/2 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `f0778bd4e9f4` | Codex · gpt-6.1-terra (rules unknown) | 1 | 1 | unknown (0/1 priced) | 100.0% | 100.0% | 50.0% | 0.0% | — | A |
| `f9a5f8dd5f34` | Claude Code · claude-haiku-5-5 | 2 | 2 | ≥ $0.56 | 100.0% | 0.0% | 0.0% | 0.0% | $0.28 | A |

## Notes

- 2 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 40 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
