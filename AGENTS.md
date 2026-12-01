# Breakouts

Small SCSS/CSS layout library published on npm as `breakouts`. Its one real idea is a
**named-line breakout grid**: a single `.breakouts` container whose column tracks grow
outward from a centred reading column, so any direct child can widen to `popout`, `feature`
or `full` with one class. Everything else (tokens, reset, typography, utilities, themes) is a
thin layer around that grid and should stay thin.

Demo site: `docs/` (GitHub Pages, cantilux.github.io/breakouts).

## Commands

```bash
npm run build            # src/_index.scss -> dist/breakouts.css + .min.css, then copies to docs/
npm test                 # compiles every entry point and theme, imports the package like a consumer
npm run changeset        # records a pending change (patch/minor/major + one line for the changelog)
npm run release:version  # turns pending changesets into the new version and CHANGELOG.md entry
```

There is no linter. After a change, run `npm test`, then open `docs/index.html` in a browser and look at the examples at narrow and wide widths.

## Releasing

Releases go through GitHub Actions on a schedule, never from a laptop: nobody runs `npm publish`,
`npm version` or `npm run release:version` by hand.

- Every user-facing change gets a changeset (`npm run changeset`) committed with it. Pick the bump
  from the public API: `patch` for fixes, `minor` for new classes, properties or variables,
  `major` for renames and removals (while in `0.x`: `minor`).
- `master` is protected by a ruleset: changes land through a pull request once the **CI** check
  (`Test, build`) is green. CI also fails if `dist/` or `docs/breakouts.css` are not up to date.
- The **Release train** runs every Thursday around 12:00 Rome time: it versions the pending
  changesets on `master`, fast-forwards `release`, and the push to `release` publishes to npm
  (trusted publishing) and deploys the demo site. Urgent fixes go in a pull request into
  `hotfix` with a `patch` changeset and ship at once. A maintainer can also run the train by hand
  (Actions > Release train > Run workflow). Details in README, "Releasing".
- No changeset, no release: the demo site deploys only from `release`, so a change to the README
  or `docs/` also needs a `patch` changeset, or it never reaches npm or GitHub Pages.

## Layout

```text
_index.scss             package root: lets `@use 'breakouts'` resolve via load paths
src/
  breakouts.scss        package "sass" entry -> forwards _index
  _index.scss           full bundle (what dist/ is built from)
  core.scss             variables + color tokens + layout
  base.scss             core + reset + base typography
  reset.scss            reset only
  utilities.scss        color, spacing, position, typography utilities
  base/_*.scss          the actual modules
  theme/_*.scss         presets: configure base/variables, then forward base modules
dist/                   generated, committed — never edit by hand
docs/                   demo page; docs/breakouts.css is a copy of dist — never edit by hand
```

`base/_colors.scss` and `base/_typography.scss` are compatibility modules that just forward
their `-tokens`/`-utilities` (or `-base`/`-utilities`) halves. New code goes in the halves.

## Architecture: ITCSS

The CSS is organised as ITCSS layers, from generic to specific. Every entry point and theme
emits them in this order, so on equal specificity the later layer wins:

| Layer      | Modules                                                                           |
| ---------- | --------------------------------------------------------------------------------- |
| Settings   | `base/_variables`, `base/_color-tokens`                                           |
| Tools      | Sass mixins and functions (no output)                                             |
| Generic    | `base/_reset`                                                                     |
| Elements   | `base/_typography-base`                                                           |
| Objects    | `base/_layout` (the grid and the older helpers)                                   |
| Components | none: Breakouts ships no components                                               |
| Utilities  | `base/_color-utilities`, `_spacing`, `_positions`, `_typography-utilities`        |

- Each module belongs to exactly one layer. A module that would mix layers gets split, as
  colours and typography were.
- Utilities are always last, so `class="container px-0"` works. Fix an override by putting the
  rule in the right layer, never by raising specificity.
- Entry points and themes forward the single-layer halves, never the compatibility modules
  `base/_colors` and `base/_typography` (they span two layers).
- The library is not utility-first: utilities stay a small, optional last layer around the grid.

## The grid

Defined in `src/base/_layout.scss`. Tracks, left to right:

```text
[full-start] --full [feature-start] --feature [popout-start] --popout
[content-start] --content [content-end]
--popout [popout-end] --feature [feature-end] --full [full-end]
```

- Each track size is a custom property on `:root`, so consumers resize the grid per scope
  without Sass. `--gap` doubles as the minimum gutter of the `full` track, which is what keeps
  content off the viewport edge on phones.
- `.breakouts > *` puts every child in `content`; `.popout`, `.feature`, `.full` and the
  `-start`/`-end` (and physical `-left`/`-right` alias) variants override it. They have the
  **same specificity**, so the modifier rules must stay *after* the `> *` rule in the file.
- `-start`/`-end` span from the outer line to the opposite `content` line (one-sided breakout).
- Nesting: a `.breakouts` that is a direct child of another is a `subgrid`. Outer line names
  it does not span are added on its edges, generated from `$-nested-areas`: a new placement
  class needs an entry there.
- `.container`, `.full-bleed*`, `.breakout*` and `.grid` are older helpers outside the named
  grid. Keep them working, don't extend them.

## Tokens and color modes

- Every public Sass variable is `!default` and configurable through `@use ... with (...)`.
  Generation details that are not meant to be configured (prefix maps, derived values) are
  private (`$-name`), so they stay out of the public API.
- `base/_color-tokens.scss` turns them into `--color-*` custom properties on `:root`, with
  overrides for `.dark`, `.light` and `prefers-color-scheme: dark` (only when neither class is
  set). Utilities and typography read only the custom properties, never the Sass variables.
- `$color-x-dark` / `$color-x-light` are the values applied in dark / light mode. When touching
  colours, check text contrast in the default, `.light` and `.dark` modes.

## Conventions

- Dart Sass module system only: `@use` / `@forward`, never `@import`. `sass:` built-ins
  through `@use 'sass:map'` etc.
- 4-space indentation, one short `//` comment at the top of each file saying what it is.
- Plain class selectors, low and flat specificity, no `!important`. Prefer logical properties
  (`margin-inline`, `inset-inline`) in new rules.
- The public API is the class names, custom property names and `!default` variable names.
  Renaming or removing any of them is a breaking change: note it and bump accordingly.
- When the API changes, update `README.md` and `docs/index.html` in the same change.
- `dist/` is committed: run `npm run build` before committing source changes.

## Skills

Skills are installed locally in `.claude/skills/` and never committed. `SKILL.md` is the
registry: which skill to use for what, where each comes from, and how to install, update, add
or remove one. If a skill listed there is missing, install it from there.

- Code changes to `src/`: **ponytail**.
- Design work on `docs/` and the visual defaults: **impeccable**, **design-taste-frontend**.
- Questions about the codebase: **graphify** first when `graphify-out/graph.json` exists
  (`graphify query "<question>"`). After changing source files, rebuild it with a full
  `/graphify` run: graphify has no SCSS/CSS parser, so `src/**/*.scss` and `docs/docs.css`
  must be added to its semantic pass as documents (`--update` would miss them).
  `.graphifyignore` keeps vendored skills and build output out of the graph.
