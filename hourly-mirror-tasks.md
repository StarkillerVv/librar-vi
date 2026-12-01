# librar-vi Hourly Release Mirror — Complete Task List

**Bot:** Librar-VI Release Mirror  
**Schedule:** Every hour (around the clock)  
**Target repo:** `StarkillerVv/librar-vi` (public)  
**Token:** Personal Access Token with `repo` scope (stored in bot context)

---

## Sources to scan (7)

| # | Repository | Releases page |
|---|------------|---------------|
| 1 | `furrVIco/furrVI-high-win10` | https://github.com/furrVIco/furrVI-high-win10/releases |
| 2 | `furrVIco/furrVI-high` | https://github.com/furrVIco/furrVI-high/releases |
| 3 | `furrVIco/furrVI-mid` | https://github.com/furrVIco/furrVI-mid/releases |
| 4 | `furrVIco/furrVI-launcher` | https://github.com/furrVIco/furrVI-launcher/releases |
| 5 | `readmet3xt-lab/foxhound` | https://github.com/readmet3xt-lab/foxhound/releases |
| 6 | `trustno1-coder/VIctory-NVIDIA` | https://github.com/trustno1-coder/VIctory-NVIDIA/releases |
| 7 | `DoubleGhosty/cool_fox` | https://github.com/DoubleGhosty/cool_fox/releases |

---

## Per-source actions (every hour)

1. Fetch the **latest release** from the source repo.
2. Create or update a matching release in `StarkillerVv/librar-vi`:
   - **Tag:** prefixed or clear (e.g. `furrVI-high-v1.0.3`, `cool_fox-v2026.11.30.01`)
   - **Name:** include source identifier
   - **Body:** original release notes **word-for-word**, then append:
     ```
     ---
     Original repository: https://github.com/OWNER/REPO
     ```
   - **Assets:** upload all assets from the source release
   - **Release label:** always **None** (`make_latest: false`, `prerelease: false`)
3. Update the corresponding download link on the webpage (`index.html`) so it points to the new release page (`/releases/tag/...`).
4. Commit the `index.html` change if the link changed.

---

## Special rules

- **Only `save-files`** is allowed to be marked as **Latest**. Never touch its label.
- All mirrored releases must be set to **None** (not Pre-release, not Latest).
- Do not create duplicates if the same tag already exists and content is identical.
- Webpage buttons should always say **View & Download** and link to the release page (not a direct asset download).

---

## Webpage categories (current structure)

- Launchers
- Save-files
- Menu
- Port builds
- Console builds

---

## One-off releases (not part of the hourly scan)

These exist in the repo but are **not** scanned hourly:

| Release | Tag | Notes |
|---------|-----|-------|
| Save Files | `save-files` | Only one marked Latest |
| Whiplash | `whiplash-2026-11-29-build1` | |
| PlayStation 5 build | `ps5-build` | |
| Xbox Series X\|S build | `xbox-series-xs-build` | |

---

## Token & access

- Classic PAT with `repo` scope is used for all API calls.
- Token is stored in the bot’s context. Rotate it periodically and update the bot if needed.

---

*Last updated: 2026-12-01*
