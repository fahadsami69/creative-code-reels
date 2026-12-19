# Creative Code Reels — landing page

Upload `index.html` to the **repository root** (same level as `README.md` and the project folders).

For Cloudflare Workers Static Assets:
- Build command: leave empty
- Build output directory / Assets directory: `/` (repository root) if deploying the repo root as static assets
- Ensure the project folders are included in the deployed assets.
- For a Pages project, set the output directory to the repository root if it accepts static root files.

The cards use relative paths so each project opens from its folder. A few projects have known standalone entry files from the repository README:
- `code-sakura/code-sakura.html`
- `particle-rose-bouquet/rose-bouquet-standalone.html`

If a card opens a 404, inspect that folder's actual entry file and update that card's href.
