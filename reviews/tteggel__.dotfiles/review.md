# Review: tteggel/.dotfiles

- Review id: `tteggel__.dotfiles-20261229110956`
- Created: 2026-12-29T11:09:56.432Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `insufficient_data`
- Suspect: none

No suspect call: no setup has ≥ 8 mature sessions.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `0d7ec272af78` | Codex · gpt-6-astra (rules unknown) | 3 | 3 | $5.45 | 33.3% | 66.7% | 0.0% | 0.0% | $5.45 | A |
| `13c50cfb184d` | Claude Code · claude-opus-5-5 (rules e3b0c4) | 3 | 2 | $2.71 | 97.5% | 0.0% | 0.0% | 0.0% | $1.02 | A |
| `1ecad62215a6` | Claude Code · claude-opus-5[1m] | 2 | 2 | unknown (0/2 priced) | 19.0% | 0.0% | 0.0% | 50.0% | — | A |
| `1f00a275fa9c` | Claude Code · claude-opus-5-6 | 2 | 0 | unknown (0/2 priced) | too young | too young | too young | 0.0% | — | A |
| `2f7870061958` | Codex · gpt-6-astra (rules unknown) | 1 | 1 | $2.38 | 0.0% | 0.0% | 2.3% | 100.0% | — | A |
| `36a44b540629` | Codex · gpt-6.1-sol (rules unknown) | 4 | 4 | unknown (0/4 priced) | 79.4% | 0.0% | 20.9% | 0.0% | — | A |
| `6034c6d82854` | Claude Code · claude-opus-5-5[1m] (rules 104c64) | 2 | 2 | $10.74 | 0.0% | 0.0% | 2.3% | 0.0% | — | A |
| `6de2bd95dde7` | Codex · gpt-6.1-sol (rules unknown) | 5 | 5 | unknown (0/5 priced) | 60.9% | 0.0% | 4.3% | 20.0% | — | A |
| `70bca88058c8` | Claude Code · claude-opus-5-5 (rules d712f4) | 3 | 2 | $8.27 | 64.1% | 0.0% | 5.5% | 0.0% | $4.82 | A |
| `76074dc78b5c` | Codex · gpt-6.2-sol (rules unknown) | 1 | 1 | unknown (0/1 priced) | 97.3% | 0.0% | 0.0% | 0.0% | — | A |
| `7bf445294be2` | Codex · gpt-6.1-sol (rules unknown) | 1 | 1 | unknown (0/1 priced) | 99.8% | 0.0% | 0.4% | 100.0% | — | A |
| `875250c8de06` | Codex · gpt-5.6-sol | 2 | 2 | unknown (0/2 priced) | 78.3% | 0.0% | 0.0% | 100.0% | — | A |
| `87587b9f65e0` | Codex · gpt-6.2-sol (rules unknown) | 2 | 1 | unknown (0/2 priced) | 100.0% | 0.0% | 0.0% | 50.0% | — | A |
| `8cbaab99db41` | Claude Code · claude-opus-5 | 1 | 1 | unknown (0/1 priced) | 86.8% | 0.0% | 0.0% | 0.0% | — | A |
| `8d226fbe9ed0` | Claude Code · claude-opus-5-5[1m] (rules d712f4) | 1 | 1 | $0.92 | 100.0% | 0.0% | 0.0% | 0.0% | $0.92 | A |
| `bcd0857b01b4` | Codex · gpt-6.1-sol (rules unknown) | 1 | 1 | unknown (0/1 priced) | 100.0% | 0.0% | 0.0% | 0.0% | — | A |
| `cbad0c5c2bb3` | Codex · gpt-6.1-sol (rules unknown) | 1 | 1 | unknown (0/1 priced) | 82.2% | 0.0% | 20.7% | 0.0% | — | A |
| `cc6aeeff9775` | Claude Code · claude-opus-5-5 (rules 4a0601) | 1 | 1 | $3.55 | 82.5% | 0.0% | 0.0% | 0.0% | $4.31 | A |
| `dd83b64c2baa` | Codex · gpt-6.1-sol (rules unknown) | 1 | 1 | unknown (0/1 priced) | 16.7% | 100.0% | 1.2% | 0.0% | — | A |
| `fde1a09a9f84` | Codex · gpt-6-astra (rules unknown) | 1 | 1 | $8.51 | 50.0% | 0.0% | 0.0% | 0.0% | $17.03 | A |

## Notes

- 3 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 3 sessions could not be scored (git failed or timed out), so they count as neither mature nor too young
- could not be scored: fdfa7d33-c9ec-4222-bc81-51ed8f4cd5ff: not_scored: every changed file was skipped (bespoke/zellij/dim-unfocused/flake.lock: lockfile; flake.lock: lockfile)
- could not be scored: 01a284f0-ff1d-7b51-8a44-e4ad2ec9b9b7: not_scored: every changed file was skipped (flake.lock: lockfile)
- could not be scored: b53443df-bade-4737-98c3-d7e83e997f0c: not_scored: every changed file was skipped (flake.lock: lockfile)
- 24 sessions have no price (unknown model, or a price that depends on prompt size)
- 1 sessions have no setup because their rules hash is unknown
- suspect call: no setup has ≥ 8 mature sessions
