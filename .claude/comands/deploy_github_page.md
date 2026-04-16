Deploy this project to GitHub Pages and return the live URL.

Follow these steps:

1. Check prerequisites:
   - Verify `git` is installed: `git --version`
   - Verify `gh` CLI is installed: `gh --version`. If missing, install with `brew install gh` and run `gh auth login`.
   - Check if `gh-pages` npm package is installed locally. If not, install it: `npm install --save-dev gh-pages`

2. Get the GitHub username and repo name:
   - Run `gh api user --jq .login` to get the authenticated GitHub username.
   - The repo name should match the project directory name (e.g. `claude_code_treasure_game-initial`).

3. Initialize git repo if not already initialized:
   - Run `git init` in the project root.
   - Run `git add -A && git commit -m "Initial commit"`

4. Create GitHub repo and push if not already set up:
   - Run `gh repo create <repo-name> --public --source=. --remote=origin --push`
   - This creates the repo, sets the remote, and pushes the code.

5. Configure Vite base path for GitHub Pages:
   - In `vite.config.ts`, set `base: '/<repo-name>/'` inside `defineConfig`.
   - This ensures assets load correctly under the GitHub Pages subpath.

6. Add deploy script to `package.json`:
   - Add `"predeploy": "npm run build"` and `"deploy": "gh-pages -d build"` to the scripts section.

7. Build and deploy:
   - Run `npm run deploy`
   - This builds the project and pushes the `build/` directory to the `gh-pages` branch.

8. Enable GitHub Pages in repo settings:
   - Run `gh api repos/<username>/<repo-name>/pages -X POST -f source[branch]=gh-pages -f source[path]=/` to enable Pages via API.

9. Wait for deployment and return the URL:
   - GitHub Pages URL format: `https://<username>.github.io/<repo-name>/`
   - Wait ~30 seconds then confirm the page is live.

Notes:
- Build output is in `./build/` (not the default `dist/`)
- The `base` in vite.config.ts must match the repo name exactly
- After the first deploy, subsequent deploys only need `npm run deploy`
- If the repo already exists, skip step 4 and just run `npm run deploy`
