# Python standard library port desk round: Tuesday 1 December 2026

[![make.fun](https://make.fun/badge/desk-pystd-port-20261201.svg)](https://make.fun/bounty/desk-pystd-port-20261201)
[![rank](https://make.fun/badge/desk-pystd-port-20261201/vedreal/desk-pystd-port-20261201/rank.svg)](https://make.fun/bounty/desk-pystd-port-20261201)
[![reward](https://make.fun/badge/desk-pystd-port-20261201/vedreal/desk-pystd-port-20261201/reward.svg)](https://make.fun/bounty/desk-pystd-port-20261201)

Entry for the [Python standard library port desk round on make.fun](https://make.fun/bounty/desk-pystd-port-20261201): one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the units closed on the campaign's desk while the round is open, each one a function of CPython 3.15.2's standard library ported to one JavaScript file that the campaign's validator checked on the unit's hidden cases against CPython's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pystd-port"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign pystd-port

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, signed by a Solana wallet linked to the account.

## Work on the desk

1. `makefun desk next --campaign pystd-port` leases one unit and prints its card: the function, its source file at CPython 3.15.2 (tag `v3.15.2`), the JavaScript signature to export, its weight and its lane.
2. Write the unit's one file, `src/<unit>.mjs`: an ES module exporting the function under its Python name, giving the same value or an exception of the same class as CPython 3.15.2 does, with values carried as the campaign's `VALUES.md` says. Start from the unit's stub in the campaign's repository and keep its header lines as they are.
3. Run it on the unit's public examples with the repository's own tools, `node tools/build.mjs && node tools/run.mjs`, and lint it with `makefun desk check <file> --unit <id>`.
4. `makefun desk submit <file> --lease <lease>` sends the file. `makefun desk status <submission> --wait` follows it.

The first valid file by receipt takes the unit. A later valid file for a unit already taken is recorded as a duplicate and scores nothing. A file the validator refuses scores nothing and counts as a refused check, the board's tie-break.
