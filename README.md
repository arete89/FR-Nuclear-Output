# FR-Nuclear-Output

A Python script that plots France's nuclear electricity generation, with a forward-looking line based on declared reactor maintenance, using data from the [ENTSO-E Transparency Platform](https://transparency.entsoe.eu).

![Example chart](docs/french_nuclear_example.png)

*Example output. The chart is regenerated each time you run the script.*

## What it shows

| Line | Style | Description |
|------|-------|-------------|
| This year, actual | Solid blue | Daily nuclear output (GW), 7-day rolling average |
| This year, availability | Dotted blue | Nuclear capacity available for the rest of the year (see [Limitations](#limitations)) |
| Previous year, actual | Solid orange | Same metric for the previous year |
| Historical average | Dashed green | Day-of-year mean over the five completed years before the current one |

From 31 December the chart rolls over to the next year, so the forecast line is never empty.

## Setup

**1. Install the dependencies** (Python 3.9+):

```bash
pip install -r requirements.txt
```

**2. Get a free ENTSO-E API key.** Register at [transparency.entsoe.eu](https://transparency.entsoe.eu/usrm/user/createPublicUser), then request RESTful API access from your account settings. The token appears under *My Account Settings → Web API Security Token*.

**3. Give the script your key.** The script reads it from the `ENTSOE_API_KEY` environment variable. It is never stored in the code, so do not paste it into `french_nuclear.py`.

macOS / Linux:

```bash
export ENTSOE_API_KEY=your_key_here
```

Windows (PowerShell):

```powershell
$env:ENTSOE_API_KEY = "your_key_here"
```

## Run

```bash
python french_nuclear.py
```

Or set the key for a single run:

```bash
ENTSOE_API_KEY=your_key_here python french_nuclear.py
```

The first run takes a few minutes because it downloads six years of hourly data. The chart is saved as `french_nuclear.png` in the current directory and also opens in a window.

## Where the numbers come from

Nothing about the capacity or the averaging window is fixed to a particular year.

| Value | Source | When to update |
|-------|--------|----------------|
| Installed nuclear capacity (about 63 GW in 2026) | Fetched from ENTSO-E (`query_installed_generation_capacity`, nuclear). If the current year is not published yet, the previous year is used. | Never, unless the query fails. Then the script falls back to the constant `FALLBACK_INSTALLED_GW` (56 GW) in `french_nuclear.py`, which you would need to adjust by hand. |
| Historical average window | The five completed calendar years before the current one (2021–2025 in 2026, 2022–2026 in 2027). Set by `HIST_YEARS` in `french_nuclear.py`. | Rolls forward automatically. Change `HIST_YEARS` for a different window. |
| Actual generation | ENTSO-E "actual generation per type", nuclear, hourly, averaged to daily | Fetched on every run |
| Planned and unplanned outages | ENTSO-E generation unit unavailability (document type A80), nuclear units only | Fetched on every run |

The availability line is calculated as:

```
available capacity = installed capacity − Σ (nominal power − available power) over all nuclear outages active that day
```

The registered capacity still includes the permanently closed Fessenheim units. They are also listed as unavailable until 2099, so they cancel out.

## Limitations

- **The dotted line is not a forecast of output.** It shows how much capacity is *available* given the maintenance windows reactor operators have declared so far. It is a ceiling. Actual output is usually lower, because reactors are throttled when demand or prices are low, or run below rated power for other reasons. Expect a step down between the end of the solid line and the start of the dotted one.
- **It is only as complete as the declarations.** Outage windows are often filed late, so availability further into the future tends to look better than it will turn out to be. Unplanned outages cannot be known in advance, and declarations are revised, so the dotted line changes from run to run.
- **Capacity is a registered figure, not a measured one.** It is not adjusted for derating, such as river-temperature limits in summer.
- **The historical average includes unusual years.** 2022, for example, saw a stress-corrosion crisis that took a large share of the fleet offline. Use `HIST_YEARS` to change the window if you want a "normal" baseline.
- **Smoothing and resolution.** Hourly data is averaged to daily values and then smoothed with a centred 7-day rolling mean, so short spikes and dips are flattened.
- **Data lags.** The latest actuals depend on when ENTSO-E receives and publishes them, so the last day or two can be incomplete or revised.
- **Leap days.** 29 February is dropped when averaging onto a non-leap year.

## Data source

All data comes from the ENTSO-E Transparency Platform, which collects generation and outage data reported by RTE (France's transmission operator) and the plant operators. It is accessed through the official REST API with the [`entsoe-py`](https://github.com/EnergieID/entsoe-py) client library. This project is not affiliated with ENTSO-E, RTE or EDF.

## License

[MIT](LICENSE)
