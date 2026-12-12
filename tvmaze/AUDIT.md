# Audit: TV Show Explorer (TVmaze API)

## Summary

I audited this project for publication twice using an AI coding assistant (GPT-6 Luna, VS Code chat) and the course audit prompt: run 1 and run 2 on 29 Nov 2026. This project uses no API keys or credentials (the TVmaze API needs none), so the audits focused on documentation accuracy, screenshots and code behaviour. Both runs found a genuine bug that I fixed.

## What was checked

- Secrets, credentials and personal data in the source files, screenshots and Git history
- Files that should be excluded, and the root `.gitignore` rules
- Setup instructions and dependencies (there are none besides a browser and Python's built-in web server)
- README coverage of purpose, data collection, persistence, user interaction, setup, learning and limitations
- Whether the README's claims match what the code actually does

**Protecting other secrets:** before each run I moved the Books to Scrape `.env` file out of the repository folder and closed all open files, because the audit tool also inspects the rest of the repository. I only allowed read-only commands.

## Run 1: findings and decisions

| # | Finding | Type | Decision | What I did / why |
|---|---|---|---|---|
| 1 | The seasons and cast screenshot was saved as `easons-cast.png`, so the README image link was broken | Confirmed | Fixed | Renamed it to `seasons-cast.png` and checked the image displays on GitHub. |
| 2 | Rights to the posters and cast photos in the screenshots | Possible concern | Verified, credit added | TVmaze has stated that crediting it as the data source with a link is sufficient for images from its API. The app footer and README already credit TVmaze; I added a sentence about the images. |
| 3 | README said API data is "never" inserted with `innerHTML`, but the code uses `innerHTML = ""` | Recommendation | Fixed | Clarified that `innerHTML` is only used with an empty string to clear sections, never to insert API content. |
| 4 | README claimed "there are no secrets in this project", which a static scan cannot prove | Recommendation | Fixed | Reworded to the narrower fact: the API needs no key, so there are no credentials to configure or protect. |
| 5 | `local-storage.png` shows my favourite shows | Recommendation | No action | They are well-known shows and reveal nothing personal. |
| 6 | Root README still showed TVmaze "In progress" and there was no `AUDIT.md` | Recommendation | Fixed | Added this file and set the status to "Complete" after the audits. |
| 7 | No license; extra ignore rules for test or build tools | Recommendation | No action | A license is not required by the assignment, and I do not use those tools. |

## Additional checks

- **Tracked files:** `git ls-files tvmaze` lists only `index.html`, `script.js`, `style.css`, `README.md` and the six screenshots.
- **Git history:** searched the TVmaze history for api_key, password, secret and token. The only match was a README sentence stating that no API key is needed.
- **Screenshots:** checked all six for personal data (browser tabs, bookmarks, emails, file paths); none visible.

## Run 2: results

- **Resolved:** the broken screenshot link and both README wording issues. Run 2 found no credentials or personal data in the files or screenshots.
- **New confirmed finding:** the README said Ctrl + click on a card opens a new tab, but the click handler always blocked the browser's default behaviour. **Fixed** in the code: Ctrl/Cmd/Shift + click now opens the card's link normally, and a plain click still opens the show in the page. I tested it on search results and favourites.
- **New recommendations:** documented exactly what is sent to TVmaze (the show ID and search text; favourites are never sent) and added `py -m http.server 8000` as a Windows alternative.
- **Repeated:** image rights (already verified in run 1) and the license (same decision).
- **Noted:** my GitHub username appears in the clone URL. This is intentional, as it is the public repository address.

## Remaining limitations

- Both audits were static reviews by an AI assistant plus my own checks; no dedicated secret-scanning tool was used, and finding no issues does not prove the project is completely safe.
- The Ctrl + click fix came after run 2, so it was verified by my own testing rather than another audit run. All three projects will get a final re-check before submission.

## Final check (run 3, 12 Dec 2026)

- **No confirmed issues.** Only the expected files are tracked, and no secrets or personal data were found. This run reviewed `script.js` after the Ctrl/Cmd/Shift + click fix and reported no problem with it.
- **Repeated recommendations, decisions unchanged:** no license; image terms (verified in run 1: TVmaze states that crediting it as the data source is sufficient); my GitHub username in the clone URL (intentional).
- **Note on independence:** during this run the assistant also read my previous audit report (`tvmaze-audit-2.md`) from my evidence folder, so it was not fully independent of earlier results.