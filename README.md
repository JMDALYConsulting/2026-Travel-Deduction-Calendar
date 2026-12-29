# Travel deduction calendar

A small static web app for estimating the business mileage and meals deductions from travel away from your tax home, such as a temporary work assignment in another city. You set up your home city, the remote city where you stay overnight, and the temporary workplace. Then you mark travel days on a year calendar, and the app totals business miles, the mileage deduction, the meals deduction, and the combined deduction.

No build step, no server, no accounts. Everything is plain HTML, CSS, and JavaScript.

## Features

- **Setup wizard** (shown on first run, and any time from the **Setup** button):
  1. Tax year (defaults to 2026; each year keeps its own settings and marks).
  2. Home city.
  3. Remote city where you stay overnight.
  4. Remote work / commute location.
  5. Distances: **Look up driving distances** geocodes the three places with OpenStreetMap Nominatim and routes them with the public OSRM server. It fills the one-way miles from home to the remote city and the round-trip miles from the remote city to the work location. The matched place names are shown so you can confirm them. You can always type or override the distances; your mileage log governs. If a lookup fails, enter the distances manually.
  6. Rates: business mileage rates and meals & incidental expenses (M&IE) per diem rates, each by date range, as editable rows. For 2026 the mileage rates are prefilled with the IRS rates of 72.5¢ (Jan 1 – Jun 30) and 76¢ (Jul 1 – Dec 31). For 2027 they are prefilled with 76.5¢ for the whole year. M&IE rates are location-specific, so they are never prefilled; the step links to the [GSA per diem lookup](https://www.gsa.gov/travel/per-diem-rates). The federal fiscal year changes on October 1, so you may need two M&IE rows. The first/last travel day percentage (75%) and the deductible share of meals (50%) are editable.
  7. Summary and finish.
- **Calendar** for the configured tax year, including leap years:
  - Marks: *Drive to {remote city}*, *Drive home*, *Commute*, and *Away overnight*. A day can have several marks.
  - Click a mark button to choose it, then click days to add or remove that mark. Click the active button again to turn it off. With no mark chosen, clicking a day only shows a hint.
  - The last day you clicked is highlighted.
  - **Select range**: click the first and last day. You can also type **From** and **Through** dates. While a range is selected (and Select range is on, or no mark is chosen), clicking a mark button applies that mark to the whole range. Commute is applied to weekdays only. Click Select range again to turn the button off and keep the range. **Deselect range** clears the selection.
  - Range buttons: mark the range as away, mark weekdays as commute, clear the range.
  - **Auto-fill away days between trips** marks each drive to the remote city and every following night until the next drive home.
  - **Undo**, and trip consistency warnings (for example, a drive home with no earlier drive out, or commute days outside an overnight trip).
- **Summary and breakdowns**: away days, commute days, business miles, mileage deduction, meals deduction, combined deduction, plus tables by mileage-rate period and by M&IE period.
- **Export and backup**: download or copy a CSV, restore from a CSV file or pasted CSV, and download or restore a JSON backup that includes the setup. A JSON backup can also be restored from the first step of the first-run setup wizard.
- Light and dark mode (follows your system setting), and a layout with 3, 2, or 1 month columns depending on screen width.

## How the estimate works

- Each *Drive to {remote city}* or *Drive home* day adds the one-way home–remote distance. Each *Commute* day adds the round-trip remote–work distance.
- Each driving day uses the mileage rate for its date. The mileage amount is rounded to cents per day, then summed.
- A drive-out or drive-home day counts as a travel day at the first/last-day percentage of that day's M&IE rate, even without an *Away overnight* mark. Other *Away overnight* days count at the full M&IE rate. The deductible percentage of meals is then applied.
- Days with miles or away status that fall outside every rate row are counted as zero and flagged in the summary.

## Run locally

Download or clone the repository, then open `index.html` in a browser. Double-clicking the file works.

You can also serve the folder, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish on GitHub Pages

1. Create a GitHub repository and push these files to it (`index.html` should be at the repository root, or in `/docs`).
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick your branch (for example `main`) and the folder (`/ (root)` or `/docs`), then click **Save**.
4. After a minute or two, the site is available at `https://<your-username>.github.io/<repository>/`.

## Privacy

Your settings and calendar marks are stored only in your browser's local storage, separately for each tax year. Nothing is uploaded to any server run by this project. Clearing browser data removes them, so keep a CSV or JSON backup.

The only network requests are the optional distance lookups in the setup wizard, which send the place names you typed to OpenStreetMap Nominatim and the resulting coordinates to the OSRM demo server.

## Third-party services

- **OpenStreetMap Nominatim** (<https://nominatim.openstreetmap.org>) geocodes place names. Its [usage policy](https://operations.osmfoundation.org/policies/nominatim/) limits use to about one request per second, requires identifying the application, and forbids heavy or bulk use. The app sends one request at a time, about 1.1 seconds apart (three per lookup). Browser requests identify themselves through the browser and the page's referrer. Data © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright).
- **OSRM demo server** (<https://router.project-osrm.org>) computes driving routes. It is a public demo service with [reasonable-use expectations](https://github.com/Project-OSRM/osrm-backend/wiki/Demo-server) and no uptime guarantee. Use it only for occasional lookups.

If either service is unavailable or blocks requests, enter distances manually.

## Disclaimer

This app gives estimates for education, not tax advice. Travel away from your tax home is generally deductible only for a temporary assignment expected to last one year or less. Self-employed travelers may use the federal M&IE per diem rate for meals but not the lodging per diem; lodging is deducted at actual cost. See [IRS Publication 463](https://www.irs.gov/publications/p463). Keep a mileage log and records of your travel. Confirm your final deduction with a CPA or EA.

Mileage rate sources: [IRS standard mileage rates](https://www.irs.gov/tax-professionals/standard-mileage-rates).

## License

MIT. See [LICENSE](LICENSE).

