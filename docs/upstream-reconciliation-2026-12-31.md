# Upstream release 6.3.1 and native checkpoint 106, 2026-12-31

## Source

- Merged: upstream's release tag `v6.3.1` (commit `4bbc8d8d`), 321 commits after
  our previous base `01714527` (6.0.0-dev). Upstream tags every release
  (`v6.0.0` … `v6.3.1`) on its `main`; a commit without a release tag at or after
  it is unreleased. From now on we merge release tags.
- Left out: two later, unreleased commits on upstream `main` (`64ba9af0`,
  `96a5131b`) and `release/7.x`, which collects breaking changes.
- `main-upstream` fast-forwarded `01714527` → `96a5131b`.
- Temporary branch `reconcile-v6.3.1` from fork `main` 105
  (`5436805c601b5aacd135ed3afe6be869da3f3f2b`).

## Fork patches on the new internals

- `fetch_once` and `snapshot_once` stay ours: upstream has no request that is sent
  once and keeps notices and absent values. Like upstream's downloads they now wait
  for an installed `HistoricalPacer`, take their deadline after that wait, and report
  the write through `on_sent`. What one request cannot serve (a split range,
  `max_requests`, `request_timeout`) is refused before anything is sent.
- `snapshot_once` reads both end markers: the old one inside the data message and the
  separate `HistoricalDataEnd`, whose dates TWS 10.54 writes in a new format. It still ends with an error on 10299
  (another series substituted), and there it still cancels, because TWS goes on. After any
  other error it no longer does: TWS has ended the request and answers a cancel with 366.
- `cancel_order_untracked` takes `&OrderCancel` instead of the cancel time as text,
  with the checks of `cancel_order_with`.

## A test that the merge made wait forever

`sender_only_cancel_does_not_divert_execution_download_or_end` expected the rows of an
`executions()` download on `order_update_stream` too. Upstream stopped that copy on
purpose (#1407): the update stream carries live fills and the first commission report of
each. The test now covers the case our broker library relies on: a download that lands
between a live fill and its commission report ends without the report, which then reaches
the update stream. Its reads are bounded, so a misrouted frame fails instead of hanging.

## Offline Windows validation

| Check | Default async | Sync only | All features |
| --- | --- | --- | --- |
| Unit tests | 2487 passed; 6 failed | 2496 passed; 1 failed | 3320 passed; 7 failed |
| Same, untouched `v6.3.1` | 2467 passed; 6 failed | 2477 passed; 1 failed | 3285 passed; 7 failed |
| Doctests | 838 passed; 3 ignored | 839 passed; 1 ignored | 1033 passed; 3 ignored |
| Clippy all targets, `-D warnings` | Passed | Passed | Passed |
| Rustdoc, `-D warnings` | Passed | Passed | Passed |

`cargo fmt --check` and `tools/check-rules-graph.sh` pass; both integration crates build
their tests (not run: no broker).

The failures are the known Windows loopback fixtures, six in `transport::async::io` and
one blocking read in `transport::sync`. In each mode the same tests fail on untouched `v6.3.1`.

Two traps for the next comparison:

- Give the untouched checkout its own `CARGO_TARGET_DIR`. Both checkouts build the same
  file name, and cargo then runs the other one's program without a warning.
- Check `docs/` out with LF (`git -c core.autocrlf=false checkout -- docs`). With CRLF
  four `docs_mirror_*` tests fail, also on untouched upstream.

## Known limit of `cancel_order_untracked`

If TWS refuses such a cancel (10147, 10148, 161), an open `place_order` stream of the
same order ends, although the order is still working. Use `submit_order` with
`order_update_stream`, as our broker library does (found in the review, rust_mail
message 1151).
