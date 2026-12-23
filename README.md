# Cumulative Precipitation Viewer

A simple website that graphs the running (cumulative) total of rainfall at two rain gage sites for any date range you choose.

## Sites and data files

Each site has two data files, which the website combines in time order:

| Site (as shown on the website) | Archive file | Live file |
|---|---|---|
| Dead Run Near Catonsville | `DR5_Precip_Archive_2009-2023.dat` | `DR5_Precip.dat` |
| UMBC Campus | `UMBC-TRC_Precip_Archive_2009-2022.dat` | `UMBC-TRC_Precip.dat` |

| | Dead Run Near Catonsville | UMBC Campus |
|---|---|---|
| Archive first record | 2009-04-09 17:19:54 | 2009-04-08 10:30:20 |
| Archive last record | 2023-02-02 12:06:00 | 2022-11-06 08:40:48 |
| Live file first record | 2023-02-12 13:58:00 | 2022-11-11 06:23:18 |

- **Archive files** are exact copies of the files of the same name in the Brain Archive folder on UrbanHydro. They are uploaded here by hand and do not change.
- **Live files** are updated automatically every hour by the Brain (see below).

Each site has two independent rain gages, so the graph shows two lines: **Rain gage 1** (red, solid) and **Rain gage 2** (dark blue, dashed). Each site's ID and location are shown under Site Information at the bottom of the page. Each site's ID and location are shown under Site Information at the bottom of the page.

## How to use the website

1. Choose a site from the **Rain Gage** menu.
2. Choose a **start date** and an **end date**. The earliest date you can pick is the first date in that site's data, and the latest is today.
3. The graph shows the running total of precipitation from the start of the first selected day (00:00) to the end of the last selected day. Every recorded entry adds its own step to the staircase, at the time it was recorded.

Other controls:
- **Reset** clears the dates and the graph.
- **Switching sites** keeps your dates. If they fall before the new site's data begins, the dates are adjusted and a note explains what changed.
- **Show running totals as a table** (below the graph) lists every entry in the selected dates with the running total for each gage. It scrolls smoothly however many entries there are, and **Download as CSV** saves the same columns for every entry in the selected dates as a file that opens in Excel.

## How the numbers are calculated

- Each line in a data file is one recorded entry: a timestamp followed by the rain amount in inches for Rain gage 1 and Rain gage 2 (for example `2023-02-12 13:58:00,0.01,0`).
- Each gage's running total starts at 0 at the start of the first selected day and goes up by each entry's amount for that gage. Entries are not combined into daily totals.
- The two gages are independent and are never added together.
- Between entries, and after the last entry in the selected dates, the line stays flat.
- Blank lines in the files are ignored (the conversion script leaves one each time it adds new data).
- Totals are shown in inches, rounded to two decimal places.

The data are raw data as recorded by the dataloggers. Exact duplicate records and blank lines, which are logging and file-handling errors, have been removed: from the archive files once, by hand, and from the live files by the website as it loads them (an entry is skipped only if its timestamp and both gage values match an earlier entry exactly). No values have been changed, no tips interpreted, and no other records removed. Quality control (QA/QC) of the data is done separately by the research team.

## Data file format

Comma-separated text, one tip event per line, no header needed:

```
YYYY-MM-DD HH:MM:SS,<Gage 1 inches>,<Gage 2 inches>
```

The page uses the date at the start of each line and the **last two columns** as Gage 1 and Gage 2.

## How the data gets here

**Live files** are updated **automatically**. Every hour, a conversion script on the Brain (the CUERE desktop that collects the LoggerNet data) converts the raw logger files, then `upload_precip_to_github.py` uploads any `.dat` file that has changed to this repository. Commits named "Update DR5_Precip.dat …" come from that script. The website shows new data within a few minutes.

**Archive files** are not touched by the Brain. If an archive file is ever replaced in the Brain Archive folder on UrbanHydro, upload the new copy here with exactly the same name, so the two stay identical.

To update a file by hand (normally not needed for live files): choose **Add file → Upload files**, upload the `.dat` file with **exactly the same file name** (names are case-sensitive) and click **Commit changes**. GitHub's web upload accepts files up to 25 MB.

## Documentation

The full documentation is kept outside this public repository, in CUERE's handoff folder:

- **Precipitation Website System Guide**: the whole workflow, every piece, and a walkthrough of all the code.
- **Precipitation Website Operations Guide**: what the system does and how to keep it running, for non-programmers.

## Changing settings

Site names, file names and gage labels are set in the `CONFIG` block near the top of the script in `index.html`. The file names can also be full web addresses if the data is moved to another server. That server must allow this site to read its files (CORS).

## Files in this repository

| File | Purpose |
|---|---|
| `index.html` | The website: page layout, controls, data reading and graph |
| `DR5_Precip_Archive_2009-2023.dat` | Archive data for Dead Run Near Catonsville (exact copy of the file in the Brain Archive folder on UrbanHydro) |
| `DR5_Precip.dat` | Live data for Dead Run Near Catonsville (updated hourly) |
| `UMBC-TRC_Precip_Archive_2009-2022.dat` | Archive data for UMBC Campus (exact copy of the file in the Brain Archive folder on UrbanHydro) |
| `UMBC-TRC_Precip.dat` | Live data for UMBC Campus (updated hourly) |
| `README.md` | This file |

The conversion and upload scripts run on the Brain and are not stored here.

The graph is drawn with [Plotly.js](https://plotly.com/javascript/), loaded from Plotly's CDN, so viewers need an internet connection.
