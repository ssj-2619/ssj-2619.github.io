# motorpool

motorpool is a single-file garage tracker for **Forza Horizon 6**. Keep tuning notes, find gaps in your race lineup, and track Car Mastery rewards. You record your builds and progress manually, without connecting a game account.

**Classic** `v1.18` · **New design** `v2_beta` · [Get started](#quick-start) · [Backups](#backups) · [Development](#development)

## Quick start

1. Open [`index.html`](index.html) on GitHub, select **Download raw file**, and open the downloaded file in your browser.
2. In **Garage**, type a car name. Pick a suggestion to fill in the model year and stock class, or enter the name manually.
3. Choose the class of your build and its race type. Add a note such as a tune share code, then select **Add car**.
4. Open **Coverage** and select the matching cell to see the car and its notes.

You can also host `index.html` on a static web server. No build step is required.

## Using motorpool

motorpool opens in Classic by default. Select **Try the new design** to switch to the beta or **Back to classic** to return. Both layouts share your garage, notes, and checklist. Your browser remembers your choice when local storage is available.

| Tab | What you can do |
| --- | --- |
| **Garage** | Filter by race type or class. Sort by name, year, or class. Flag a car to set it aside without deleting it. |
| **Coverage** | Find gaps across six race types and eight classes. Amber outlines mark Horizon Play targets. |
| **Spins & Unlocks** | Track 170 cars with Wheelspins, Super Wheelspins, credits, or car unlocks. Search by model or perk. Use `CR` for credits and `CAR` for car unlocks. |
| **Dirt Routes** | Compare dirt and asphalt percentages across 20 routes. Each route counts equally toward the average. |

The **Track completion** gauge (**Race coverage** in the beta) counts how many of the 48 cells have at least one active car. Two B-class Dirt Racing builds cover one cell. Set both aside and that cell becomes empty.

In **Spins & Unlocks**, use **Remaining** to find unchecked cars. **Check all** and **Uncheck all** only affect visible results in expanded groups.

## Backups

> [!IMPORTANT]
> Your browser saves progress in local storage, separate from `index.html`. Export a backup before you move the file or clear browser data. Use the backup to transfer progress to another browser, device, or site.

- **Export backup** downloads both collections as `fh6-backup-YYYY-MM-DD.txt`. Save any changes in the garage form before exporting. The file contains JSON and has a 5 MB limit.
- **Import backup** replaces your garage. If the backup includes a checklist, choose **Replace checklist** to restore it or **Keep mine** to retain your current checks.
- **Clear garage** removes garage entries and keeps your Spins & Unlocks progress.

If two tabs edit the same field, review the conflict warning. Choose **Save** again to keep your edit or **Cancel** to use the saved version.

## Data sources and offline use

- **Car suggestions** come from the [Forza Wiki](https://forza.fandom.com/wiki/Forza_Horizon_6/Cars). Offline, you can use cached suggestions or enter cars manually.
- **Spins & Unlocks** uses a [verified snapshot](data/wheelspin/manifest.json) of 673 Car Mastery trees from [Nova's Autoshow](https://forza.nerdyderg.com/).
- **Dirt Routes** uses names from the [Forza Festival Playlist](https://forza.net/fh6playlists). Surface percentages are estimates.

The checklist and route data are embedded in `index.html`. The app requests fonts from Google Fonts and uses local fallbacks when offline.

## Development

Edit [`index.html`](index.html) for changes to the HTML, CSS, or JavaScript. The [tests](tests/) and [data tools](scripts/) require Node.js 22 or later. Run these commands from the repository root.

```sh
npm install
npx playwright install chromium
npm run data:check
npm test
```

Skip the Chromium download if the runner detects Edge on Windows or you set `BROWSER_EXE` to a compatible browser executable. Use `PLAYWRIGHT_PACKAGE_PATH` for a custom Playwright installation.

| Command | Purpose |
| --- | --- |
| `npm run data:check` | Verify the local data package and compare its rewards, perk names, and aliases with the app. |
| `npm test` | Run the full regression suite, including browser, storage, and accessibility checks. |
| `npm run test:continuity` | Run just the 11 saved-data and backup compatibility checks. |
| `npm run visuals` | Capture screenshots at desktop and mobile widths. |
| `npm run benchmark` | Measure garage and checklist performance. |
| `npm run benchmark:storage` | Measure saves, including time spent waiting for the write lock. |
| `npm run benchmark:animations` | Measure animation performance. |

Browser tests use isolated profiles and [sample data](tests/fixtures/). Reports go to `motorpool-reports` in the system temporary directory. Set `MOTORPOOL_REPORT_DIR` to change the destination.

### Checking saved data before a release

Run `npm test` before each release. The suite checks both `index.html` and `index-test.html` using the same browser address, then tests rollback, offline use, and backup transfers between clean browser profiles. Run `npm test -- index-test.html` to target the preview in the rest of the suite too.

Keep the [v1 sample backup](tests/fixtures/backup-v1.json) unchanged when the exporter evolves. Add a separate sample for each new format so future releases still have to read older files.

### Refreshing Car Mastery data

1. Run `npm run data:refresh -- --dry-run` to scan Nova's Autoshow and preview changes without writing files.
2. Run `npm run data:refresh` to fetch and validate the data again. A successful scan replaces [`data/wheelspin/`](data/wheelspin/). Keep unrelated files out of this directory.
3. Run `node scripts/build-wheelspin-data.cjs` and replace the `SPIN_UNLOCK_CARS` block in `index.html` with the printed output. Preserve existing name aliases so older checklists still work.
4. Run `npm run data:check` and `npm test` before submitting the update.

## Contributing

- **Data corrections** — Include the model year and car name or the route name, the proposed change, and a source.
- **Bug reports** — Include your browser, steps to reproduce the issue, and the expected and actual results. Use sample data to keep personal backups private.
