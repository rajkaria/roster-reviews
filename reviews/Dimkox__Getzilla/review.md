# Review: Dimkox/Getzilla

- Review id: `Dimkox__Getzilla-20261210182346`
- Created: 2026-12-10T18:23:46.765Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `01eda165bfa6` | Claude Code · claude-opus-5-5 | 1 | 0 | $1.36 | too young | too young | too young | 0.0% | — | A |
| `06ddd746ee83` | Codex · gpt-6.2-sol | 3 | 1 | unknown (0/3 priced) | 0.0% | 0.0% | 0.1% | 0.0% | — | A |

## Notes

- 5 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 1 sessions could not be scored (git failed or timed out), so they count as neither mature nor too young
- could not be scored: 01a25add-84db-7fd2-a624-26c67d780c5d: not_scored: every changed file was skipped (architecture/system.yaml: over 5000 lines (5463))
- 6 sessions have no price (unknown model, or a price that depends on prompt size)
- 3 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
