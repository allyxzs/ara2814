# Contributing to ARA 2814

Thank you for helping improve ARA 2814, the **Heritage Guide** agent in the Wars series — a local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles

- **Local-first:** the core experience must work from `index.html` with no account, no tracking, and no required network calls. Do not add analytics, external fonts, or CDN dependencies.
- **Trilingual parity (i18n):** every user-facing string, prompt, and document section must exist in English, Portuguese (pt-BR), and Spanish (es). If you add or change text in one language, update the other two in the same change — `README.md`, `README.pt-BR.md`, and `README.es.md` must stay in step, as must `docs/guide.md`.
- **Heritage care:** promote respectful visiting, accessible routes, and honest interpretation of memorials, including whose names are missing. For the Heritage Guide role, prefer precise site guidance, named places, and honest uncertainty.
- **Accessibility:** keep keyboard navigation, visible focus, sufficient contrast, and language switching working at all times.

## Before you commit

1. Open `index.html` locally and try the feature in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass. The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request.
3. If you changed documentation, re-read `docs/guide.md` and `examples/scenarios.md` for consistency with the new behavior.
4. Add a line to `CHANGELOG.md` describing the change.

## Commit style

Use short, imperative commit messages that name the change, for example `Add detailed usage guide` or `Fix Spanish prompt wording`. One logical change per commit keeps history reviewable.

## Pull requests

Describe what changed, why, and how you tested it (including the `node tests/run.mjs` output). Mention any language you could not update so a reviewer can help with translation.

## Contribuir (PT) · Contribuir (ES)

**PT:** Mantenha o projeto local-first e a paridade trilíngue EN/PT/ES; rode `node tests/run.mjs` antes de enviar e atualize os três READMEs juntos.

**ES:** Mantén el proyecto local-first y la paridad trilingüe EN/PT/ES; ejecuta `node tests/run.mjs` antes de enviar y actualiza los tres README juntos.
