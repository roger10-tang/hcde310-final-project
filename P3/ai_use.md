# P3 AI Use

[Course AI Use Card](https://canvas.uw.edu/courses/1959879/pages/ai-use-card)

This covers our AI use since HW6 (submitted 2026-11-29).


## Won

2026-12-03 — P3/README.md: new file. Claude drafted the P3 write-up from
the repository: who the app is for, what each tee-time post combines, our design and technical
choices, what GolfCore and Open-Meteo each supply, the three JSON files, the run and test
steps, the limitations and the next steps.

2026-12-06 — Claude Code (Opus 5) read the code, the Git history since
November 29, the HW6 notes and the P3 README to work out what we had actually built and what
AI had touched since HW6. No project files changed by that reading.

2026-12-06 — P3/ai_use.md: Claude Code drafted this file from the
repository's Git history and file contents, and from our answers about who did the December 3
work. It asked before writing rather than guessing at entries it had no record of.


## Roger

2026-12-06 — Codex drafted `P3/testing.md` from Roger's notes from three user sessions and a Mac mini setup check. Roger supplied the observations, including why a tester wanted to close a tee-time post and where the README confused the setup tester.

Codex added the recruitment route and saved state in `app.py`, exposed the controls in `templates/index.html` and `static/counts.js`, moved the existing tests into `tests/test_app.py`, and added checks for the new behavior. It reviewed the diff against the starting commit and ran all eight automated checks. The new checks exercised the second-browser view, persistence after restart, the closed state, reopening, and requests from a different browser session. The API lookups were offline during those checks.

Codex updated the P3 README and Copilot context to describe the current behavior and clarified that pytest is optional for users following the setup steps.

## Reflection
