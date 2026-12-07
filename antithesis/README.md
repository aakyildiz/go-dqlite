# go-dqlite findings from Antithesis testing

A 5-voter dqlite cluster, embedded through go-dqlite's `app` package and exercised through
its `database/sql` driver, was tested on Antithesis. Four of the six bugs found involve
go-dqlite; they are written up in `findings/` with the steps, evidence and a suggested fix.

| Priority | Finding | Package | Harm |
| --- | --- | --- | --- |
| P0 | [03](findings/03-stale-reads-after-failed-rollback.md) a refused ROLLBACK/COMMIT leaves the transaction open on a pooled connection | `driver` (triggered by dqlite refusing it during a WAL checkpoint) | acknowledged writes lost, stale reads |
| P0 | [01](findings/01-go-dqlite-retry-after-leadership-lost.md) a write is retried after "leadership lost" (LEADERSHIP_LOST mapped to `driver.ErrBadConn`) | `driver` | writes applied twice |
| P1 | [02](findings/02-go-dqlite-panics-on-peer-connection-errors.md) panics in the accept goroutine on peer connection errors (and #425) | `app` | healthy node crashes |
| P2 | [04](findings/04-go-dqlite-commit-ignores-context.md) `Tx.Commit`/`Tx.Rollback` ignore the caller's context | `driver` | COMMIT hangs ~15 min |

All four reproduce on `v3` at `24e5a16` (this fork's base) with dqlite `ab62a0d`.

The workload, the minimal reproduction for each finding, and the two dqlite findings
(05, 06) are on the `antithesis` branch of the dqlite fork:
https://github.com/aakyildiz/dqlite/tree/antithesis/antithesis

To check a fix made on this fork, point the workload at it with the `GO_DQLITE_REPO` and
`GO_DQLITE_COMMIT` build args (`antithesis/repros/Dockerfile`,
`antithesis/dqlite/node/Dockerfile` in the dqlite fork) and run
`antithesis/repros/run-local.sh NN` for the finding.
