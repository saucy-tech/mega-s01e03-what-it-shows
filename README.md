# S01E03 · what it shows

Fresh work for the [MEGA.dev S01E03 “what it shows” challenge](https://hq.mega.dev/challenges/what-it-shows). The support desk merged two distinct date problems into incident #4471; this repo separates their reports into a parser problem (379 reports) and a hint problem (33 reports), records the engineering outcomes, and ships a signed knowledge-base page with the reproducible evidence behind the split.

Key artifacts:

- [Signed kb page (.svx)](support-kb/src/routes/kb/incidents/4471-split/+page.svx)
- [Rendered desk page (standalone HTML)](support-kb/rendered/4471-split.html) — download and open in a browser
- [Parser ticket](https://github.com/saucy-tech/mega-s01e03-what-it-shows/issues/1): 379 reports
- [Hint ticket](https://github.com/saucy-tech/mega-s01e03-what-it-shows/issues/2): 33 reports
- [Reproducible report groups and report IDs](evidence/report-groups.json)

## Quickstart / reproduce

Use Node.js 22.17 or newer. The only npm scripts are defined in [`support-kb/package.json`](support-kb/package.json) (`analyze` and `build`); there is no dev-server script.

```sh
cd support-kb
npm ci --ignore-scripts
npm run analyze
npm run build
```

- `npm run analyze` runs `node --experimental-strip-types ../scripts/analyze.mjs`. It re-derives the report groups from `support-kb/src/lib/data/` and rewrites `evidence/report-groups.json` plus the per-cause report-ID lists in `evidence/` (`parser-report-ids.txt`, `hint-report-ids.txt`).
- `npm run build` runs `vite build && node ../scripts/package-rendered.mjs`. The build prerenders the kb and writes `support-kb/rendered/4471-split.html` with CSS inlined. Its signature is `Brandon`; `RenderStamp` derives the visible desk reference.

## Layout

- `support-kb/` — the prerendered SvelteKit knowledge base (its own `package.json`/`package-lock.json`). See [`support-kb/README.md`](support-kb/README.md) for the supplied kb’s purpose and conventions.
  - `support-kb/src/routes/kb/incidents/4471-split/+page.svx` — the signed page added for this challenge; the original `#4471` page remains at `support-kb/src/routes/kb/incidents/4471/+page.svx`.
  - `support-kb/src/lib/kb/` — components and classification logic (including `SplitSummary`, `RenderStamp`, and `causes.ts`); counts and the desk reference are rendered by components, not copied into static markup.
  - `support-kb/src/lib/data/` — the ticket-system exports the logic runs on (reports, desk notes, tenant records).
  - `support-kb/rendered/4471-split.html` — the standalone HTML snapshot produced by the build.
  - `support-kb/vite.config.js` — static-adapter prerender config listing the kb entries.
- `scripts/` — `analyze.mjs` (regenerates the evidence report groups) and `package-rendered.mjs` (inlines CSS and writes the standalone rendered page).
- `evidence/` — [`report-groups.json`](evidence/report-groups.json) and the per-cause report-ID lists.
- `issues/` — the prepared GitHub issue material for the split: `parser.*` and `hint.*` (titles and bodies) plus the proposed closing comments (`parser-close.md`, `hint-close.md`).
- [`publication-plan.md`](publication-plan.md) — the plan recorded before the issues were created.

## Sources and limits

`support-kb/src/` starts from the course’s supplied 2026-10-04 export.
Its accepted decisions, classification logic and data are preserved. The added page and `SplitSummary` component use the original logic.
The live engineering update, read on 2026-10-28, says #4471 closed on 2026-10-05:
parser fixed; hint won’t fix because booking-v3 retired.

The export has 427 rows and 412 unique report IDs. Repeated IDs have identical content.
The desk files five reports read as a one-day move under parser; they are included in 379.
The page’s counts and desk reference are rendered by components, not copied into static markup.

Export: `kb-export-267efc5e.zip`, 30,743 bytes, SHA-256 `267efc5ea61aca6efaaca842160ac4d0377d56bcbf5123e61c604d6ae99597f2`.

## License

No license file is present in this repository.
