# Review: dhamnaik-lab/Eod-Charting-Platform

- Review id: `dhamnaik-lab__Eod-Charting-Platform-20261211194307`
- Created: 2026-12-11T19:43:07.843Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `25f730b7a487` | Codex · gpt-6-astra (rules unknown) | 3 | 3 | $58.62 | 95.1% | 0.0% | 0.1% | 0.0% | $20.54 | A |
| `48ebb3a00cb7` | Codex · gpt-6.1-sol (rules unknown) | 16 | 16 | unknown (0/16 priced) | 66.9% | 0.0% | 2.5% | 0.0% | — | A |
| `5dc636f481a1` | Codex · gpt-6.2-sol | 11 | 11 | unknown (0/11 priced) | 66.2% | 0.0% | 0.3% | 0.0% | — | A |
| `68830acd34e2` | Codex · gpt-6-astra (rules unknown) | 3 | 3 | $72.24 | 69.6% | 0.0% | 2.3% | 0.0% | $34.62 | A |
| `963ffd7d7f5f` | Codex · gpt-6.1-sol (rules unknown) | 9 | 9 | unknown (0/9 priced) | 94.8% | 0.0% | 0.3% | 0.0% | — | A |

## Notes

- 4 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 40 sessions have no price (unknown model, or a price that depends on prompt size)
- 4 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
