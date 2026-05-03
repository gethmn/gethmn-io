# gethmn.io

Landing page for [Hypomnema](https://github.com/gethmn/hypomnema) — `hmn`,
a local daemon that indexes a Markdown directory and exposes search and
change events to any consumer (commonly via MCP).

Built from the [`procrastivity/astro-bones`](https://github.com/procrastivity/astro-bones)
template.

## Local dev

    nvm use            # or check Node 22+
    npm install
    npm run dev

## Deploy

Pushes to `main` auto-deploy via Cloudflare Pages.

## Logo assets

Logo SVGs live in `public/`:

- `logo.svg` — primary mark (regular variant). Used in the page hero.
- `favicon.svg` — favicon (bold variant). Browser tab icon.

Source assets are maintained in
[gethmn/hypomnema/art](https://github.com/gethmn/hypomnema/tree/main/art).
The visual identity reference is
[hypomnema-visual-identity.md](https://github.com/gethmn/hypomnema/blob/main/notes/vibe/hypomnema-visual-identity.md).
When the upstream identity updates, copy fresh files into `public/` here.

The wordmark "hypomnema" is rendered as text (system Avenir Next on
Apple, gracefully degrading on other platforms) — there's no separate
wordmark SVG.

## Structure

Single-page site. All page content + styles live in
`src/pages/index.astro`. The base layout in `src/layouts/BaseLayout.astro`
is from the skeleton.

## Updating install commands

The three commands shown on the page (`curl ... install.sh | sh`,
`brew ...`, `cargo install hypomnema`) are hardcoded in the page. Edit
`src/pages/index.astro` when they change.

## Notes

- The `install.sh` referenced in the universal install command is not yet
  hosted at `gethmn.io/install.sh`. When ready, drop the install script
  into `public/install.sh` — Astro will serve it at the right path.
