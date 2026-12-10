# dupefind 1.0.0 certification report

Reviewed revision: `574b15a49c5b07096e95a29acb0dc97d1eb3ebf7`. Neither release archive contains this report.

## Final scorecard

| Item | Result | Evidence |
| --- | --- | --- |
| 1 | PASS | 22 exports, callable signatures, aliases and ordinary scan/plan results checked against PyPI 0.2.0. Deliberate changes documented. |
| 2 | PASS | The exact export list resolves from `dupefind`; public examples import from that package. |
| 3 | PASS | Public examples and doctests executed, including all four Python examples in README. |
| 4 | PASS | Strict mypy passed and the wheel ships `py.typed`. |
| 5 | PASS | Invalid size, missing path and usage diagnostics do not repeat rejected input. Genuine output errors remain distinct from closed readers. |
| 6 | PASS | Contracts cover content grouping, identity, report fields, empty files, size filters, ordered issues and non-mutating plans. |
| 7 | PASS | Independent byte-equality groups, file identities and metadata on native temporary files; SHA-256 confirmed by CertUtil and hashlib. |
| 8 | PASS | Clean wheel install and actual 0.2.0 upgrade in separate venvs; console script and module CLI run from outside the checkout. |
| 9 | PASS | Bounded argument diagnostics, genuine stream errors, real closed pipes and mixed present/missing inputs on both platforms. Repeated observer callbacks do not revisit indexed issues. |
| 10 | PASS | Eight native Windows interpreters and Ubuntu 3.14.4 under a non-root account. Opt-in and platform-specific results listed below. |
| 11 | PASS | Both native files passed strict Twine. README and GUIDE describe traversal, dry-run, file streams and scope. |
| 12 | PASS | Dated 1.0.0 changelog records deliberate behavior changes, closed-pipe exit and the supported append-only issue sink. |
| 13 | PASS | Version 1.0.0, Production/Stable, Python 3.10 through 3.14, MIT metadata, project links and no runtime dependencies. |
| 14 | PASS | All 21 wheel entries and 23 sdist files inspected. RECORD, license, typing marker and console entry point verified. |
| 15 | PASS | Ruff format and lint, strict mypy and pytest passed independently. |
| 16 | PASS | Independent audit verified packages, install/upgrade, native and WSL recordings, exact modification times and both mutation rounds. No open findings. |
| 17 | Ready | Release branch `release/1.0.0`; merge and registry verification are recorded separately. |
| 18 | PASS | Twelve distinct deliberate changes were detected across thirteen independent author trial runs, with clean baseline and restoration. |
| 19 | PASS | Five independent lenses converged on the reviewed revision. |

## Interpreter results

| Platform and CPython | Passed | Skipped |
| --- | ---: | ---: |
| Windows 3.10.19 | 200 | 3 |
| Windows 3.11.9 | 200 | 3 |
| Windows 3.11.11 (Blender) | 200 | 3 |
| Windows 3.12.12 | 200 | 3 |
| Windows 3.13.2 | 200 | 3 |
| Windows 3.13.17 | 200 | 3 |
| Windows 3.14.2 | 200 | 3 |
| Windows 3.14.2t (GIL disabled) | 200 | 3 |
| Ubuntu 3.14.4 (WSL, unprivileged user) | 193 | 10 |

Native Windows source runs skipped the two POSIX permission tests and the single opt-in installed-wheel case. With the opt-in enabled, Windows 3.13.2 passed 201 cases with two POSIX skips. The Ubuntu run included the installed-wheel case and permission tests; it skipped ten Windows-only or filesystem-specific cases.

## Distribution and upgrade

The baseline wheel from public PyPI (0.2.0) had SHA-256 `45a05d9f29f4c5f92d72c34e48f95dc040aa86f49423be02dd6de9ed136f9531`. The audited 1.0.0 wheel had SHA-256 `b2de422e58ee960c739ec0998e5557965c9b06232a3e1055c405ef2e131c6d57`; the sdist `b54c80c1c655dfc76b6edc036f4c014defb4b4d4bfbb4a0cdc282c7bd1dc1670`. The preceding wheel's runtime files match the reviewed build byte for byte; the wheel metadata reflects the README clarification.

## Independent QA

| Lens | Result | Evidence |
| --- | --- | --- |
| A: API and docs | PASS | 22 names/signatures and legacy results checked. Temporary NTFS dry runs confirmed the download-marker exception; JSON timestamps matched file metadata. |
| B: Correctness and references | PASS | Four scan variants across 29 temporary paths compared with byte grouping, stat, file identities and CertUtil. Both cleanup simulations preserved fixture metadata and contents. |
| C: Robustness | PASS | Real reader-closed pipes, genuine output failures, append-only issue indexing and bounded diagnostics checked in Windows and Ubuntu. Four final focused checks passed with identical runtime. |
| D: Packaging and end to end | PASS | Both archives and nine interpreter records inspected. Separate fresh and genuine upgrade venvs; both CLI routes, exact JSON timestamps and unchanged dry-run fixtures. |
| E: Contract strength | PASS | Eleven independent mutations detected on the final revision, including erased JSON modification times; all 16 source file hashes restored after each. |

## Author mutation evidence

| Mutation | Test that failed |
| --- | --- |
| Default to SHA-1 | `test_default_keys_stay_sha256_of_the_content` |
| Exclude the minimum size | `test_min_and_max_size_are_inclusive` |
| Exclude the maximum size | `test_min_and_max_size_are_inclusive` |
| Ignore the empty-file option | `test_empty_files_can_be_left_out` |
| Keep the caller's mutable pattern list | `test_patterns_given_as_a_list_are_stored_as_a_tuple` |
| Overcount reclaimable bytes | `test_stats_count_the_work` |
| Allow repeated issues | `test_issue_keeps_first_entry_and_preserves_input_order` |
| Ignore appended issue entries | `test_consumer_can_seed_the_first_issue_between_yields` and `test_progress_can_seed_the_first_issue_for_a_later_root` |
| Change invalid usage status | `test_bad_arguments_exit_1_on_stderr` |
| Return success when stdout closes | `test_closed_stdout_pipe_exits_without_traceback` |
| Print rejected arguments | `test_error_does_not_repeat_input` |
| Erase JSON modification times | `test_json_mtime_matches_the_real_file_stat` |
