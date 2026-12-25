# Review: catlas-minecraft/catlas-web

- Review id: `catlas-minecraft__catlas-web-20261225104200`
- Created: 2026-12-25T10:42:00.641Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `06710b11047f` | Codex · gpt-5.6-luna (rules unknown) | 5 | 5 | unknown (0/5 priced) | 0.0% | 100.0% | 94.3% | 20.0% | — | A |
| `3c3e0c981175` | Codex · gpt-6.3-astra (rules unknown) | 2 | 2 | unknown (0/2 priced) | 86.4% | 0.0% | 4.5% | 0.0% | — | A |
| `4681af2e9fe4` | Codex · gpt-6.3-astra (rules unknown) | 4 | 0 | unknown (0/4 priced) | too young | too young | too young | 25.0% | — | A |
| `5bad753c72b5` | Codex · gpt-6.3-astra (rules unknown) | 1 | 0 | unknown (0/1 priced) | too young | too young | too young | 0.0% | — | A |
| `a980d592f42f` | Codex · gpt-6.3-astra (rules unknown) | 10 | 10 | unknown (0/10 priced) | 2.0% | 90.0% | 5.7% | 40.0% | — | A |
| `f4133d67f504` | Codex · gpt-5.6-luna (rules unknown) | 2 | 2 | unknown (0/2 priced) | 0.0% | 100.0% | 23.6% | 0.0% | — | A |

## Notes

- 6 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 25 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
