# solana-fundflow-watch example

This repository runs the [solana-fundflow-watch](https://github.com/sixstarlab/solana-fundflow-watch) GitHub Action, pinned to `v0.1.11`, on two public Solana addresses. It shows what a passing check and a failing check look like.

| Workflow | Checks | Expected |
|---|---|---|
| `control-check-healthy` | The Squads v4 program, which has no upgrade authority | Passes |
| `control-check-weak` | The council multisig used in the Drift takeover of 2026-04-01 (2 of 5 keys, no time lock) | Fails, because the check flags it weak |

Both use the free public Solana node, which holds no key. For your own program, keep the node URL in a repository secret.

Apache-2.0. See the main repository's `LICENSE`.
