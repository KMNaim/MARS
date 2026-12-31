# MARS tools

Browser extensions is built to speed up work in the MARS portal. Each one is a Chrome extension in a zip file. They also work in Edge and other Chromium browsers.

These are personal tools. They are not made or endorsed by the company that runs MARS, and I take no responsibility for mistakes made while using them. Check the result on screen before you move on, and make sure your employer allows browser extensions before you install anything.

## The tools

| Tool | What it does | Download | Guide |
|---|---|---|---|
| MARS Quick Complete | Double-press Space or Enter to click Complete, then OK | [MARS_QuickComplete_updated.zip](MARS_QuickComplete_updated.zip) | [Read](MARS_QuickComplete/README.md) |
| MARS GRID Match Validator (MARS_NO_Ignore) | Warns you when the GRID Match count does not equal Alerts plus No Match | [MARS_GRID_Match_Validator.zip](MARS_GRID_Match_Validator.zip) | [Read](MARS_NO_Ignore/README.md) |
| MARS Notifier Ultra 4.9 | Pop-up alerts and grid notes when a page contains words or markers you set | [Version 4.9.zip](Version%204.9.zip) | [Read](MARS_4.9/README.md) |
| 90 Days Date Helper | Floating box with today's date and the date 90 days back on Look Back pages | [90_Days_Date_Helper.zip](90_Days_Date_Helper.zip) | [Read](Date-Helper/README.md) |
| MARS Production Booster 5.0 | Keyboard shortcuts for reason codes, bulk clicks, Complete, plus an address search helper | [V5.zip](V5.zip) | [Read](Prod_V5/README.md) |
| Bulk Radio Selector 1.2.1 | Picks every Alert or No Match radio button on a review page in one click | [bulk-rads-v1.2.1.zip](bulk-rads-v1.2.1.zip) | [Read](Bulk-Rads/README.md) |

The [Production Hour Tracker](https://github.com/KMNaim/MARS_Production_Tracker) links to all of these from its sidebar.

## Installing any of them

The steps are the same for every tool.

1. Download the zip and extract it. Keep the extracted folder somewhere permanent, because the browser reads the extension from that folder every time it starts.
2. Open `chrome://extensions` (in Edge, `edge://extensions`).
3. Turn on Developer mode, top right.
4. Click Load unpacked and choose the extracted folder that contains a file called `manifest.json`. Some zips have a folder inside a folder, so open one level down if the browser says it cannot find the manifest.
5. Reload the MARS page.

Pin the extension from the puzzle-piece menu if you want its icon in the toolbar.

To update, download the new zip, replace the old folder, and press the reload arrow on the extension's card.

## Running more than one

MARS Production Booster 5.0 already contains the GRID Match check, so you do not need the separate Validator next to it. Quick Complete and the Booster both listen to the keyboard on MARS pages; pick one, or turn off the Booster shortcuts you do not want in its popup.

## Problems

Open an issue on this repository and say which tool, which browser, and what you expected to happen.
