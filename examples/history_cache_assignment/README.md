# Assignment history-cache artifacts

This folder contains reviewed public-demo artifacts for the Browser Use side of
the Optexity take-home pipeline:

```text
Browser Use agent -> raw history -> deterministic compiler -> action cache
```

## Included examples

| Example | Task | Cache result |
|---|---|---|
| `roboform/` | Fill full name, two address lines, and city | 4 deterministic input candidates; no compiler issues |
| `books_to_scrape/` | Home -> Mystery -> page 2 -> The Girl You Lost | 5 deterministic candidates across four URLs; no compiler issues |

Each example includes the exact generated `browser_use_action_cache.json` used
for the documented replay. The matching `raw_history.json` is represented by a
SHA-256 manifest instead of being committed.

## Why raw history is not committed

`raw_history.json` contains model reasoning plus complete browser and DOM state.
`HISTORY_CACHE.md` therefore treats it as sensitive runtime data that must not be
committed. The manifest records the exact file hash, byte size, source URL, and
task so the local evidence can still be verified byte-for-byte.

The companion [Optexity PR](https://github.com/inosritika/optexity/pull/1)
contains the generated `test_automation_cached.json`, conversion evidence, and
result tables.
