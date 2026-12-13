# My News: setup (about 15 minutes, on a computer)

1. Make a free account at github.com and create a **public** repository named `mynews`.
2. Get a Gemini API key at aistudio.google.com (free tier; do not turn on billing).
3. In the repository: Settings > Secrets and variables > Actions > New repository secret.
   Name `GEMINI_API_KEY`, value: your key. Never put the key in a file.
4. Settings > Pages > Source: **GitHub Actions**.
5. Unzip the download. Use "Add file > Upload files" and drag in everything inside `mynews`,
   keeping the folders. The `.github` folder is hidden on many computers (Mac: Cmd+Shift+.).
   If it does not upload, use "Add file > Create new file", type
   `.github/workflows/update.yml` as the name and paste that file's contents.
6. Actions tab > Update news > Run workflow. Wait for the green check.
7. On your phone open `https://YOUR-USERNAME.github.io/mynews/`
   - iPhone (Safari): Share > Add to Home Screen
   - Android (Chrome): menu > Add to Home screen

## Check the YouTube matches
Open the run log and read the `channel: asked -> found` lines. For a wrong or missing one,
add its id in `sources.json`: `{"name": "PGurus", "id": "UC..."}`
(on the channel page: About > Share channel > Copy channel ID).

## Good to know
- Updates about every 3 hours; GitHub sometimes runs late.
- The page and source list are public to anyone who has the address.
- Summaries use only the feed text or video description, not the video itself.
  Headlines with no such text (mostly Google News and Republic) have no summary.
- AI summaries can be wrong. Open the story before relying on or sharing it.
- If GitHub pauses the schedule, re-enable it in the Actions tab.
