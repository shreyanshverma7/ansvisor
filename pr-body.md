## Summary

New brands start from an empty prompt list. This adds an open library of prompt sets by industry to the repo, and a **From the library** tab in **Prompts › Add prompt** to add them from.

**The library (`prompts/library/`)**

- Five industries to start, 30 prompts each (10 per funnel stage): `saas.yml`, `ecommerce-fashion.yml`, `travel.yml`, `fintech.yml`, `b2b-services.yml`. Each prompt has a `stage` (TOFU/MOFU/BOFU) and an optional `topic`; a text may hold `{brand}` and `{category}`.
- `schema.json` (JSON Schema 2020-12) for the files, and a `README.md` on adding an industry.
- `web/src/lib/prompt-library/library.test.ts` validates every file against the schema, and checks what a schema can't: no prompt twice in a file, only known placeholders, every stage covered, every filled-in prompt within the app's 500-character limit, one file per industry and language.

**The picker**

- Pick an industry, preview its prompts, filter by stage, tick the ones that fit (or all shown), choose the platforms under **Track on**, click **Add**. Nothing is added before that.
- `{brand}` is filled from the brand's name. `{category}` is typed once in the picker: a brand has no category field, and its `industry` is a fixed list ("Technology", "Finance & Banking") that doesn't read well inside a question. Prompts that need a category say **Needs a category** until one is typed. Each file carries a `category_example` shown as the field's hint. Happy to fill it from another brand field if you prefer one.
- The picked prompts go in through the existing `importPrompts` action, the same call as Bulk import. So the plan's prompt limit holds (prompts past it are saved **Waiting · plan full**, with the same note before adding), texts the brand already tracks are left out (and shown as **Already tracked** in the preview), plan engines are filtered as before, and each prompt keeps its funnel stage (TOFU → Learn, MOFU → Compare, BOFU → Choose).
- **Topic** defaults to the library's topics (created for the brand when it has none by that name, as a file's Topic column does in Bulk import), or every prompt can go under one of the brand's own topics.

**How the app reads the files**

The web app can't read the repo's root at runtime, so the YAML is copied into `web/src/lib/prompt-library/library.json`, the same way `/help` is copied into `approved-articles.json`: a file snapshot test fails while it is out of date, and `yarn test -u src/lib/prompt-library` refreshes it. The picker loads the JSON only when its tab is opened.

**Notes**

- Adding prompts happens in the web app's `importPrompts` server action (`web/src/lib/prompt-writes.ts`), so `server/src/routes/prompts.js` is untouched.
- Two dev dependencies in `web/`, used by the test only: `yaml` (to read the files) and `ajv` (to check them against `schema.json`).
- UI copy is in `web/messages/en.json` only (`prompts.library.*`, `prompts.addDialog.library`); the other languages fall back to English until translated.
- Help: a new **Add from the library** section in `help/prompts/add-prompts.md` (150 words), and `approved-articles.json` refreshed. Also a line in `docs/guides/prompts.mdx` and in CONTRIBUTING's ways to contribute.

## Related issue

Closes #3532

## How to test

```bash
cd web
yarn test src/lib/prompt-library src/components/prompts/library-import-prompts.test.tsx
```

In the app (`bash scripts/quickstart.sh`, demo account): **Prompts › Add prompt › From the library**, pick **SaaS**, type a category, tick a few prompts, **Add**. I added three to the demo brand this way; they were saved with their stage (`learn` / `compare` / `choose`), the library's topics and the brand's location, and show as **Already tracked** on the next open.

Ran locally: `yarn typecheck`, `yarn lint`, `yarn format:check`, `npm run version:check`, and the full `yarn test` in `web/`.

## Screenshot

![From the library tab in Add prompt](https://raw.githubusercontent.com/shreyanshverma7/ansvisor/353a818ba9af74f3eea312f1f8b8206a56ec7950/from-the-library.png)

## Type of change

- [x] `feat` — New feature
- [ ] `fix` — Bug fix
- [ ] `chore` — Maintenance / dependencies
- [ ] `docs` — Documentation only
- [ ] `refactor` — Code change that neither fixes a bug nor adds a feature
- [x] `test` — Adding or updating tests

## Checklist

- [x] Branch follows the naming convention (`feature/`, `fix/`, `chore/`, `docs/`) — see [CONTRIBUTING.md](https://github.com/ansvisor/ansvisor/blob/main/CONTRIBUTING.md)
- [x] Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
- [x] `yarn lint` passes (run from `web/`)
- [x] `yarn typecheck` passes (run from `web/`)
- [x] `yarn format:check` passes (run from `web/`)
- [x] Changes are focused — one concern per PR
- [x] Help article updated under `help/` (or no user-visible change) — see [help/README.md](https://github.com/ansvisor/ansvisor/blob/main/help/README.md)
