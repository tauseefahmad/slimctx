# Changelog

## 0.1.7 — 2027-01-02

- JSON output from a command with an explicit --limit N (or -L N) of 30 or less now keeps every array item up to N, so a list the model asked for is no longer sampled down to 4 items
- README and landing page: real-session replay saving updated to under 1%

## 0.1.6 — 2026-12-31

- Long output now keeps every error line. Before, a log with many spread-out errors kept only about the first 14-18 from the middle; the 40-line budget now limits only context lines and warnings
- README and landing page now state the saving on replayed real sessions (1%) next to the benchmark (82%)

## 0.1.5 — 2026-12-29

- Outline-first no longer blocks a Read that sets allow_large: that is an explicit request for the whole file, so it now goes straight through

## 0.1.4 — 2026-11-28

- ls -l output now keeps each file's modification date (and size), and listing rows are no longer folded into '… N similar lines', so the model sees every file without reopening the stash

## 0.1.3 — 2026-10-28

- Explicit reads and greps rewritten by rtk's hook (rtk read, rtk grep) are now recognised, so slimctx no longer truncates files the model asked to read when both plugins are installed

## 0.1.2 — 2026-10-25

- PowerShell 'Select-Object -First/-Last N' now counts as an explicit read, like head/tail, so the lines the model picked are never cut
- Transcript replay check now covers PowerShell results too

## 0.1.1 — 2026-10-24

- Test filter no longer drops PASS lines from a script's own report: the jest header pattern now needs a test file path, and quoted script bodies (python -c "...") no longer count as a test-runner hint
- Truncation keeps section headers from the omitted middle of sectioned output, so every section stays visible
- Release script no longer adds a co-author trailer

## 0.1.0 — 2026-10-22

- First release: post-run output condensing for Claude Code and Codex, lossless stash, cross-call dedup, Grep/Glob caps, outline-first reads, reply-style rules, gain/audit/doctor reports.
