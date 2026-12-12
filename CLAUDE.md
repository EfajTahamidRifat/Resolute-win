# Resolute for Windows: brief for AI assistants

This public repo is only the **Windows build robot** for Resolute Browser (and later
its test downloads). The source, docs and decisions live in the private repo
`EfajTahamidRifat/resolute-browser`: read its `CLAUDE.md` and `docs/MAINTAINING.md`
first, and log every change there.

- Never commit Resolute source, secrets, keys or signing certificates here.
- Builds read the private source with secret SOURCE_TOKEN and lock saved progress
  with secret STATE_KEY (same names as in Resolute-public).
- Proprietary licence (LICENSE); keep Chromium's notices (NOTICE).
- The owner is not a Chromium expert: explain changes in plain language.
