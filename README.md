# Larkspur Pantry box desk (product repository)

Built by [trp2-harness](https://github.com/Firaolgosa/trp2-harness) during the Sim Hours Larkspur Pantry runs
(the final, unknown client). Every commit except this README was made by the harness: one per release, naming
the run, the order and the issue (`issues/NNNN.md`). `mold.json` holds the rules the product was built from:
numbered rules with their sources (policy pages and the team's interview answers), marked defaults, the
world's tool list and the approval channel.

Larkspur's world has no line-item refund tools, so the harness built its **tool-catalog desk**
(`tooldesk.py`): it gathers facts with the world's read tools, asks a model for actions, and checks every
action in code (ids and values must come from the facts, money only at the order's line prices, approval
rules held, a refused action decided once more, then handed to a person). The holdout checks that gated
each release live in the harness repository (`checks/generic/`) and are never copied here.

- `main`: the product from run `01a28fab…` (scored 69, the best Larkspur run), v1.0.0.
- `products/<product_id>`: the product each run built, so every commit in the harness's `RELEASES.md` is here.

| branch | run | Sim Hours score | releases |
|---|---|---|---|
| `products/larkspur-pantry-c4d9d9` | `01a28d78…` | not scored: the gate failed (an approval limit nobody named) | none shipped |
| `products/larkspur-pantry-3315de` | `01a28eb9…` | 43 | v1.0.0 |
| `products/larkspur-pantry-591eff` | `01a28ef1…` | 62 | v1.0.0 |
| `products/larkspur-pantry-82810c` | `01a28f51…` | 66 | v1.0.0, change order v1.1.0 (#2) |
| `products/larkspur-pantry-e5b827` | `01a28fab…` | 69 | v1.0.0 |

What each run got wrong and what changed between runs is in the harness repository's `RESULTS.md`, and
its known gaps are in `CLAIMS.md`.
