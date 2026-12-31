# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Public Agent Skill and Claude Code plugin that turns a YAML spec into architecture, flow and system design diagrams (SVG, PNG, draw.io, TSX, HTML). The CLI is bundled into the skill so it runs with no install. The plugin marketplace and `npx skills add` install from this repo, so `main` reaches users before an npm release does.

## Run and check

```
pnpm install
pnpm build                       # src/ -> skills/orrery/scripts/orrery.mjs + vendor/; commit it with every src change
pnpm lint
pnpm typecheck
pnpm test
node scripts/build.mjs --check   # fails when the bundle does not match src/
node scripts/check-repo.mjs      # dashes, home paths, manifests, versions, links, doc snippets, gallery
npx -y @sagargupta1610/skillcheck@0.2.5 lint skills
node evals/scripts/selftest.mjs  # no model calls
```

CI runs all of these, with the tests on Ubuntu and Windows across Node 22, 24 and 26. Windows is in the matrix on purpose: paths, output names and CLI child processes differ there.

`pnpm gallery` re-renders `examples/`. `pnpm sync-icons` rebuilds the icon catalogs and the counts the docs quote from the pinned vendor downloads; `--latest` re-pins them.

## Not visible in the code

- A published GitHub release runs `publish.yml`: Gemini CLI archive, npm `@sagargupta1610/orrery` (trusted publishing), `.mcpb` bundle, MCP Registry. The tag has to equal the `package.json` version. After a release, move the Action pin in `README.md` (the SHA and its `# vX.Y.Z`): `check-repo.mjs` compares only a pin written as `@vX.Y.Z`.
- `pages.yml` deploys `site/` (its own pnpm project) to https://sagargupta.online/orrery/ from `main`. Gallery captions come from `examples/README.md`, so a new example needs an entry there.
- One version sits in `package.json`, both `.claude-plugin/` manifests, `plugin.json`, `gemini-extension.json`, `mcpb/manifest.json`, `server.json`, SKILL.md metadata and the CHANGELOG head; `check-repo.mjs` fails on skew. The root `plugin.json` (Copilot CLI, Cursor) allows only its listed keys.
- Generated, never edited by hand: `orrery.mjs` and `vendor/` in `skills/orrery/scripts/`, `assets/icons/*.json` and `assets/fonts/metrics.json` in `skills/orrery/`, `examples/*.svg|png`.
- README pictures are drawn, never edited as SVG: `docs/*.svg` by `pnpm gallery` from the YAML beside them, `docs/readme/*.svg` by `python scripts/build_pictures.py` from the CLI's own output on `evals/selftest/specs/good.yaml`. No gate checks the second set, so rerun it after a renderer, review or command change.
- On Renovate branches `icons.yml` rebuilds the icon pins (without `--latest`: vendor packs re-pin only by hand or with its `latest` input), bundle and gallery and commits as github-actions[bot], which `renovate.json` lists in `gitIgnoredAuthors`. Renovate's hosted app cannot run build scripts itself.
- Workflow actions are pinned by commit SHA with a `# vX.Y.Z` comment, which Renovate keeps current. Never go back to a tag.

## Contracts in the source

- Every renderer draws the Scene that `src/layout/` produces. Geometry rules live once, in `src/check/`; the review's overlap findings come from its diagnostics.
- `skills/orrery/references/spec.md` is the spec contract; keep it in step with `src/spec/`.
- `src/patch/`, `src/mcp/`, `src/doc/` and `src/watch.ts` take helpers from `src/cli/io.ts` and `args.ts`, never from `src/cli/index.ts`, which imports them (import cycle). Journey modules take `SIZES` from `src/layout/sizes.ts` for the same reason.
- `OWN_LAYOUT` (journey, sequence, timeline) kinds place every node themselves; review and check rules that assume ELK layers skip them through it.
- `orrery review` writes `<base>.review.look.png` only when the display PNG is larger than 1568 px; the agents and `loop.md` read that name.
- Evidence reads `path:line#identifier` (or `path#identifier`, or a resource address); importers write that form and `orrery verify` reads it.

## Gotchas

- ELK options do not cascade: every group needs the full option set, or its children ignore layering and placement.
- `elk.layered.considerModelOrder.strategy` crashes elkjs 0.12 inside groups, so spec order comes from semi-interactive crossing minimization with `elk.position` hints.
- The base ELK options break cycles depth first (greedy past `ELK_BUDGET`, 150 edges). A spec with a loop also runs the greedy breaker, which wins when its first backward edge comes later in the spec.
- One layout serves both skins: group headers keep clear of the stage header width too (`headerText` in `src/layout/groups.ts`), and `titleBox` in `src/check/geometry.ts` copies `stageHeaderBox` in `src/render/stage/draw-groups.ts`. Change the two together.
- ELK ignores node and edge labels without `text`; always pass it.
- The vendored ELK file stays `.cjs`: the root `package.json` is `"type": "module"`. The ESM bundle needs the `createRequire` banner in `scripts/build.mjs` because `yaml` is CommonJS.
- `tsconfig.json` sets `erasableSyntaxOnly` (Node runs `src/` with types stripped): no parameter properties, enums or namespaces.
- YAML flow mappings split on commas: `note: Sharp, 512 MB` inside `{...}` becomes a key.
- AWS `_Light` and `_Dark` resource files are named for the background they suit: `_Dark` is the white glyph for dark themes.
- `python -I` ignores `PYTHONIOENCODING`; use `sys.stdout.reconfigure(encoding="utf-8")` to print vendor text on Windows.
- Library packs (`github`, `ibm`, `logos`, `si`, `tabler`, `ph`) have no `<pack>.json`, and `renderIcon` throws unless `loadIconLibraries` ran first. Bumping one of those npm dev dependencies changes its sha256 pin: re-run `pnpm sync-icons`.
- Overlay groups (`around:`) are never in the ELK graph, so an edge ending on one is routed after layout; handing it to ELK crashes with "Referenced shape does not exist".
- `layout()` can run a second pass to widen groups or pad them for a header. Keep it one recursion.
- SVG ids carry a `<name>-<theme>-<hash>` prefix and TSX swaps the prefix for `useId()`, so every new id goes through it.
- `skin: stage` never moves anything: it recolors the classic layout. Stage work must not change classic output (`gallery --check`). Its luminance cutoff stays loose enough that Chrome keeps the anti-aliased edges of thin strokes, and lit dashed lines use masks with `maskUnits="userSpaceOnUse"` (a straight line has a zero-height box).
- Biome reads a call to a function named `fit` as a focused test.
- `local:<name>` icons exist only inside `withLocalIcons`, one scope per render; pass `parseSpec` the spec's real path, because `icons:` paths resolve against its folder.
- Hooks run in `HOOKS` order, and notation must run after anything that reroutes. A hook that draws curves sets `AfterLayout.routing`, never `model.routing`: both themes share the model.
- ELK `mrtree` throws on the free ports made when `merge` is on, so trees and mind maps stay on `layered` and `kinds` places the nodes.
- Command placeholders count from `$0` and an unmatched `$N` stays verbatim; use named `arguments:` or `$ARGUMENTS`, never `$1` for the first one.
- A sequence's edges are its messages in spec order: every pass keeps them unmerged and ordered.
- PNG and draw.io always get a still scene (resvg would draw packets at the origin). Defaults are classic skin, light theme, static; `skin: stage` animates with `relay` unless `animate` says otherwise.
- Edge labels that fit beside their route get no ELK label layer. `layoutGridded` lays some kinds out twice and keeps the compact result only when it saves canvas without adding crossings or warnings.

## Rules here

- Everything here is public: no personal names in skill bodies (say "the user"), no home paths, no private project names. Author and owner fields are the exception.
