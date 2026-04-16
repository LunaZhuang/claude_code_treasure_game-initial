Deploy this project to Vercel and return the production URL.

Follow these steps:

1. Check if Vercel CLI is installed by running `vercel --version`. If not installed, run `npm install -g vercel`.

2. Build the project first with `npm run build` to ensure there are no build errors.

3. Deploy to Vercel production using `vercel --prod --yes`. If this is the first deployment and authentication is needed, run `vercel login` first and ask the user to complete the login in their browser.

4. After deployment completes, extract and display the production URL from the output.

5. Report the final production URL to the user clearly so they can visit it.

Notes:
- Build output is in `./build/` directory (not the default `dist/`)
- If Vercel asks about framework detection, it is a Vite project
- If prompted for project settings interactively, use `--yes` flag to accept defaults or specify: build command `npm run build`, output directory `build`, install command `npm install`
