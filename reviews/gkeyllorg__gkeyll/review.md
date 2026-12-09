# Review: gkeyllorg/gkeyll

- Review id: `gkeyllorg__gkeyll-20261209165419`
- Created: 2026-12-09T16:54:19.493Z
- Entire data: yes
- Evidence level: A (observational)
- Label: `suspect`
- Suspect: e0969b715ba1

Setup e0969b715ba1 is flagged. Comparing sessions of the same difficulty tercile, its bad outcomes (reverted, or more than 30% of its lines reworked by a human) have odds 12.33 times the other setups' (95% CI 2.17 to 70.09, p 0.0083). This is observational evidence, not proof.

## Setups

| Setup | Harness · model | Sessions | Mature | Spend | Survival | Reverted | Rework (human) | Unattended | $/surviving change | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `229adeb76f33` | Codex · gpt-6-astra (rules unknown) | 2 | 2 | $7.68 | 0.0% | 0.0% | 5.1% | 50.0% | — | A |
| `247cc446a8a5` | Codex · gpt-5.6-sol | 2 | 2 | unknown (0/2 priced) | 0.0% | 0.0% | 0.0% | 0.0% | — | A |
| `5d58148ee8b1` | Codex · gpt-5.6-terra (rules unknown) | 2 | 2 | unknown (0/2 priced) | 0.4% | 0.0% | 5.5% | 0.0% | — | A |
| `6bdbcf6d6357` | Codex · gpt-6-astra (rules unknown) | 84 | 70 | $339.23 | 25.6% | 2.9% | 3.7% | 15.5% | $17.78 | A |
| `c904f216add7` | Claude Code · claude-sonnet-5 | 13 | 10 | unknown (0/13 priced) | 19.1% | 0.0% | 3.7% | 15.4% | — | A |
| `e0969b715ba1` | Codex · gpt-5.6-terra (rules unknown) | 24 | 19 | unknown (0/24 priced) | 24.7% | 21.1% | 27.5% | 0.0% | — | A |

## Notes

- 19 sessions are too young or have no commit: a session is mature at ≥ 5 first-parent commits and ≥ 6 h before HEAD
- 22 sessions could not be scored (git failed or timed out), so they count as neither mature nor too young
- could not be scored: 6f89bea1-4fdc-4596-95ee-ce8feb67f4ff: not_scored: time budget
- could not be scored: 5abe0a96-4b25-4cdb-8f78-bfd23eaa4e5e: not_scored: time budget
- could not be scored: c705d149-e422-45a7-8435-7e5a9a3ab71b: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a0ad1e-11f9-7021-8974-6d89c028f708: not_scored: time budget
- could not be scored: 01a0ad24-832d-7822-84a5-6f3989702300: not_scored: time budget
- could not be scored: 01a0b049-6a6d-7392-a2cd-492d85317398: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a0b151-bf0c-7ac2-994b-9cdfd1b4efaf: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a0e936-dd6c-7ca1-b875-87b1638f052a: git blame core/unit/ctest_dg_bin_ops.c timed out
- could not be scored: 01a0fbd7-ea20-76b0-bcb7-cf9ff0aa5098: not_scored: time budget
- could not be scored: 01a11713-c6e3-7e11-8021-5cc75fa7f896: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11748-7181-7b53-a5c5-664a6329b6e8: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a1174b-a78a-73f2-9d9c-c343d7d2cda0: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a1174d-cfd2-70d0-abda-5f969b0c7cf9: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11756-76e8-75b2-ae24-32ce450883ee: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11759-765e-7041-a069-caa0d0516cd9: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11763-978d-75b1-b7ed-87fcffedea25: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a1177e-0b9c-7cf0-89fc-d325ffd1ed12: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11795-d42e-7542-bb7f-2117b26bd447: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11d8c-4629-7202-9298-1f3aa6162aee: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a11ed7-8a94-7870-b837-1fb0c678fe8d: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a12257-e34a-7372-8036-82253f7b47fa: git blame gkeyll/lua/Tool/runregression.lua timed out
- could not be scored: 01a12284-ebde-7af0-b11f-5b72d38b6a75: git blame gkeyll/lua/Tool/runregression.lua timed out
- 54 sessions have no price (unknown model, or a price that depends on prompt size)
- 19 sessions have no setup because their rules hash is unknown
- suspect call: difficulty-matched odds ratio 12.33 (p 0.0083) for e0969b715ba1 vs the rest
