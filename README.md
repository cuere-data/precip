# Cumulative Precipitation Viewer

A simple website that graphs the running (cumulative) total of rainfall at two rain gauge sites for any date range you choose.

## Sites

| Site (as shown on the website) | Data file |
|---|---|
| Dead Run Near Catonsville | `DR5_Precip.dat` |
| UMBC Campus | `UMBC-TRC_Precip.dat` |

Each site has two rain gauges, so the graph shows two lines: **Gage 1** (red, solid) and **Gage 2** (blue, dashed). Each site's ID and location are shown under Site Information at the bottom of the page.

## How to use the website

1. Choose a site from the **Rain Gage** menu.
2. Choose a **start date** and an **end date**. The earliest date you can pick is the first date in that site's data, and the latest is today.
3. The graph shows the rain total building up day by day from the start date. The start date shows only that day's rain, and the end date shows the total for the whole period.

Other controls:
- **Reset** clears the dates and the graph.
- **Switching sites** keeps your dates. If they fall before the new site's data begins, the dates are adjusted and a note explains what changed.
- **Show daily values as a table** (below the graph) lists each day's rain and running total.

## How the numbers are calculated

- Each row in a data file is one tip event: a timestamp followed by the rain amount in inches for Gage 1 and Gage 2 (for example `2023-02-12 13:58:00,0.01,0`).
- All tips on the same calendar date are added together to give that day's rain for each gauge.
- Days with no tips count as 0, so the line stays flat on dry days. This includes days after the last record in the file.
- Blank lines in the file are ignored (the conversion script leaves one each time it adds new data).
- Totals are shown in inches, rounded to two decimal places.

## Data file format

Comma-separated text, one tip event per line, no header needed:

```
YYYY-MM-DD HH:MM:SS,<Gage 1 inches>,<Gage 2 inches>
```

The page uses the date at the start of each line and the **last two columns** as Gage 1 and Gage 2.

## How the data gets here

The data files are updated **automatically**. Every hour, a conversion script on the Brain (the CUERE desktop that collects the LoggerNet data) converts the raw logger files, then `upload_precip_to_github.py` uploads any `.dat` file that has changed to this repository. Commits named "Update DR5_Precip.dat …" come from that script. The website shows new data within a few minutes.

To update a file by hand (normally not needed): choose **Add file → Upload files**, upload the `.dat` file with **exactly the same file name** (names are case-sensitive) and click **Commit changes**. GitHub's web upload accepts files up to 25 MB.

## Documentation

The full documentation is kept outside this public repository, in CUERE's handoff folder:

- **Precipitation Website System Guide**: the whole workflow, every piece, and a walkthrough of all the code.
- **Precipitation Website Operations Guide**: what the system does and how to keep it running, for non-programmers.

## Changing settings

Site names, file names and gauge labels are set in the `CONFIG` block near the top of the script in `index.html`. The file names can also be full web addresses if the data is moved to another server. That server must allow this site to read its files (CORS).

## Files in this repository

| File | Purpose |
|---|---|
| `index.html` | The website: page layout, controls, data reading and graph |
| `DR5_Precip.dat` | Rain gauge data for Dead Run Near Catonsville |
| `UMBC-TRC_Precip.dat` | Rain gauge data for UMBC Campus |
| `README.md` | This file |

The conversion and upload scripts run on the Brain and are not stored here.

The graph is drawn with [Plotly.js](https://plotly.com/javascript/), loaded from Plotly's CDN, so viewers need an internet connection.
