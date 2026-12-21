# Contributing to ARA 2895 · Historian

Thank you for helping improve this Traditions-family, local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** the page must work offline from `index.html` with no account, server, analytics or tracking. User data stays on the device unless explicitly exported.
- **Trilingual parity (i18n):** every user-facing string, prompt, label and document section must exist in English, Português (pt-BR) and Español with equivalent meaning. Never add a feature in only one language.
- **Historical rigour:** distinguish documented fact, inference and legend; cite sources; flag uncertain dates instead of inventing precision.
- **Accessibility:** semantic HTML, keyboard navigation, visible focus, sufficient contrast and meaningful alt text.

## Workflow
1. Fork and create a focused branch.
2. Edit `index.html` and, when behaviour changes, update `docs/guide.md`, `examples/scenarios.md`, all three READMEs and `CHANGELOG.md`.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass, including i18n parity between EN, PT and ES strings.
4. Open the page locally in a browser, switch through EN/PT/ES, and verify layout, exports and offline use.
5. Commit with a clear, imperative message (for example `Add chronology export`) and open a pull request describing the change in at least English, noting any translation updates.

## Content guidelines
- Prefer primary sources and reputable scholarship; link or cite them.
- Respect community and Indigenous heritage protocols: seek permission for sensitive material, credit custodians, and do not publish restricted knowledge.
- Use inclusive, precise language for peoples, places and traditions; preserve historical spellings when quoting, with modern equivalents noted.

## Reporting issues
Include browser, language selected, steps to reproduce, expected versus actual behaviour, and — for historical content — the source that supports the correction.
