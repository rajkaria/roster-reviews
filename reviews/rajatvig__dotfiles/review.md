# Review: rajatvig/dotfiles

- Review id: `rajatvig__dotfiles-20261221104402`
- Created: 2026-12-21T10:44:02.474Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `no_suspect`
- Suspect: none

No setup is flagged: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05. The highest matched odds ratio is shown for context only.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0894fa896d2c` | Claude Code · claude-fable-5-2 (rules 073509) | 2 | 2 | unknown (0/2 priced) | 90.0% | 100.0% | 68.6% | 0.0% | — | A |
| `9c1e2c07abb1` | Claude Code · claude-fable-5-2 (rules e3b0c4) | 16 | 14 | unknown (0/16 priced) | 84.4% | 14.3% | 2.7% | 0.0% | — | A |
| `c0e52d1377ae` | Claude Code · claude-fable-5-2 (rules f12f95) | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `cadaacfff36d` | Claude Code · claude-fable-5-1 | 1 | 1 | unknown (0/1 priced) | 93.6% | 0.0% | 0.8% | 100.0% | — | A |

## Notes

- 1 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 1 sessions could not be scored (git failed or timed out), so they count as neither mature nor too young
- could not be scored: cecbda70-2b1c-4302-876f-cbec1f078d13: not_scored: every changed file was skipped (flake.lock: lockfile)
- 20 sessions have no price (unknown model, or a price that depends on prompt size)
- 0 sessions have no setup because their rules hash is unknown
- suspect call: no setup with ≥ 8 mature sessions has a difficulty-matched odds ratio above 1 at p < 0.05
