# MARS tools

Browser extensions I built to speed up work in the MARS portal. Each one is a Chrome extension in a zip file. They also work in Edge and other Chromium browsers.

These are personal tools. They are not made or endorsed by the company that runs MARS, and I take no responsibility for mistakes made while using them. Check the result on screen before you move on, and make sure your employer allows browser extensions before you install anything.

## The tools

| Tool | What it does | Download | Guide |
|---|---|---|---|
| MARS Quick Complete | Double-press Space or Enter to click Complete, then OK | [MARS_QuickComplete_updated.zip](MARS_QuickComplete_updated.zip) | [Read](#mars-quick-complete) |
| MARS GRID Match Validator (MARS_NO_Ignore) | Warns you when the GRID Match count does not equal Alerts plus No Match | [MARS_GRID_Match_Validator.zip](MARS_GRID_Match_Validator.zip) | [Read](#mars-grid-match-validator) |
| MARS Notifier Ultra 4.9 | Pop-up alerts and grid notes when a page contains words or markers you set | [Version 4.9.zip](Version%204.9.zip) | [Read](#mars-notifier-ultra-49) |
| 90 Days Date Helper | Floating box with today's date and the date 90 days back on Look Back pages | [90_Days_Date_Helper.zip](90_Days_Date_Helper.zip) | [Read](#90-days-date-helper) |
| MARS Production Booster 5.0 | Keyboard shortcuts for reason codes, bulk clicks, Complete, plus an address search helper | [V5.zip](V5.zip) | [Read](#mars-production-booster-50) |
| Bulk Radio Selector 1.2.1 | Picks every Alert or No Match radio button on a review page in one click | [bulk-rads-v1.2.1.zip](bulk-rads-v1.2.1.zip) | [Read](#bulk-radio-selector-bulk-rads) |

The [Production Hour Tracker](https://github.com/KMNaim/MARS_Production_Tracker) links to all of these from its sidebar. Every zip also contains a copy of its own guide, so you can read it after extracting.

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

---

## MARS Quick Complete

Finish a MARS record from the keyboard. Click a reason code with the mouse, double-press Space (or Enter) to click Complete, then double-press again to click OK.

Download: [MARS_QuickComplete_updated.zip](MARS_QuickComplete_updated.zip) (version 1.0). Works in Chrome, Edge and other Chromium browsers.

### Install

1. Extract the zip.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on Developer mode.
3. Click Load unpacked and choose the `MARS_QuickComplete` folder.
4. Reload the MARS page.

### How to use it

1. Click a reason code button on the page.
2. Press Space twice, quickly (within about a third of a second). The extension clicks Complete.
3. When the confirmation box appears, double-press again. The extension clicks OK.

Enter works the same way as Space. A small box in the top right corner tells you what the extension just did.

If you double-press before picking a reason code, you get "Pick a reason code first" and nothing is clicked. The extension also ignores the keys while your cursor is in a text box, or while Ctrl, Alt, Shift or Cmd is held down.

Reason codes it recognises: CANT, GEOG, DOB, DEF, DEAD, DUPE, PROB, FINE, NAME, LOC, GEND, IMAT, JAIL, NMIS, NRSK, RISK and WHIT. If your MARS screen uses another code, add it to the `REASON_CODES` list at the top of `content.js`.

### Click OK automatically

Open `content.js` in a text editor and change

```js
const AUTO_CONFIRM = false;
```

to `true`. After Complete is clicked, the extension waits up to four seconds for the confirmation box and clicks OK itself, so one double-press finishes the record. Save the file, press the reload arrow on the extension's card in `chrome://extensions`, then reload MARS.

### Limit it to MARS pages

By default the extension is allowed on every website. It only acts when it finds the buttons it knows, but a visible OK button on an unrelated site would also be clicked by a double-press. To avoid that, open `manifest.json` and replace

```json
"matches": ["<all_urls>"]
```

with the MARS addresses you use, for example

```json
"matches": ["https://*.rdc.com/*", "https://*.rdc.eu.com/*"]
```

Reload the extension afterwards.

### A note on the old instructions

The `README.txt` inside the zip describes an earlier version that used a single Space press. The current code needs a double-press. This page is the correct one.

[Back to top](#mars-tools)

---

## MARS GRID Match Validator

Catches a count that does not add up before you submit. When the Inquiry Match Completion box opens, the extension checks that Total GRID Match Count equals Total Alerts plus Total No Match. If it does not, a red warning covers the screen with the three numbers.

Download: [MARS_GRID_Match_Validator.zip](MARS_GRID_Match_Validator.zip) (version 1.1). In the Production Hour Tracker sidebar this one is labelled MARS_NO_Ignore.

### Install

1. Extract the zip.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on Developer mode.
3. Click Load unpacked and choose the `MARS_GRID_Match_Validator` folder.
4. Reload the MARS page.

### How it works

You do nothing. Open a record, click Complete as usual, and the extension reads the numbers in the completion box.

- If the numbers add up, you see nothing.
- If they do not, a red box titled GRID MISMATCH DETECTED shows the GRID Match total, the alerts, the no-match count, and what the total should have been (alerts plus no match).

Close the box with Acknowledge or the × in the corner, go back, and find the grid you missed. The warning appears once per set of numbers, so it will come back if you reopen the completion box and the numbers change.

### Where it runs

Only on `mars.rdc.eu.com` and `mars.rdc.com`. It has no settings and no toolbar popup, and it does not send anything off the page.

### If you also use Production Booster

[MARS Production Booster 5.0](#mars-production-booster-50) has the same check built in, shown as a browser alert box. Use one or the other, or you will get two warnings.

[Back to top](#mars-tools)

---

## MARS Notifier Ultra 4.9

Eight hours of reading the same screen is a long time to stay sharp. This extension watches the MARS page for words, icons and grid IDs you tell it about, and shows a coloured pop-up when it finds one. You write the rules yourself, or let it pull a shared set from GitHub.

Download: [Version 4.9.zip](Version%204.9.zip). Works in Chrome, Edge and other Chromium browsers.

### Install

1. Extract the zip. You get a folder called `Version 4.9`.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on Developer mode.
3. Click Load unpacked and choose the `Version 4.9` folder.
4. Reload the MARS page.

Clicking the toolbar icon does nothing. To open the settings, right-click the icon and choose Options, or go to `chrome://extensions`, open Details on the extension and click Extension options.

### Two kinds of pop-up

Alert rules are coloured boxes with a message. Each rule has a keyword, a message, an optional exception, a colour, a font size, a screen position, and an on/off switch.

Related Info notes are yellow boxes tied to one or more grid IDs. When a grid ID from the note appears on the page, the box shows your note for that grid.

Every pop-up has a button that highlights the matching text on the page, and an × to dismiss it for now.

### Writing a keyword

A plain keyword matches anywhere in the page text, ignoring case. A few extras:

| You write | It means |
|---|---|
| `fraud, sanction` | either one (a comma means OR) |
| `fraud + sanction` | both must be present (a plus means AND) |
| `"MS"` | the exact word only, so it will not match inside another word |
| `class:xyz` | any element whose class contains `xyz` |
| `img:flag` | any image whose address contains `flag` |
| `r-icon-name` | an element with that icon class |
| `badge:TEXT` | a badge whose text is exactly `TEXT` |
| `strike:TEXT` | struck-through text containing `TEXT` (`strike:any` matches any struck-through text) |

Combine them: `fraud + "MS", sanction` means (fraud and the word MS) or sanction.

The Exception field uses the same syntax. If the exception matches, the pop-up stays hidden even when the keyword matches.

The scan skips text that is already inside an alert box and the Instructions side panel, so the extension does not trigger on its own messages or on the instruction text.

### Keyboard shortcuts

| Keys | Action |
|---|---|
| Shift + Q | Dismiss all pop-ups on screen |
| Shift + D | Turn all pop-ups off, or back on, in every tab |

### Settings page

- Add, edit and remove rules and notes. Press Save All Rules Locally or Save Notes Locally to keep your edits.
- Export (Copy) and Import (Paste) move your rules or notes between computers as plain text.
- Clear Backdated Grids removes notes older than 180 days. Old ones show a red badge. Save afterwards to make the removal permanent.
- A Duplicate Grid Scanner box at the top lists any grid ID that appears in more than one note.
- A dark and light theme switch.

### Shared rules from GitHub

The extension downloads two files from a public repository every two minutes while auto-sync is on: `alert_rules.json` and `grid_info.json` from `sabbirrahmanleon/MARS-Notifier-Database`. New entries are merged into yours and duplicates are skipped; your own rules are kept. Tick or untick Auto-sync for rules and for notes on the settings page, or use the Sync buttons to pull once.

Two things to know about this. Someone else maintains that repository, so rules from it can show messages on your screen that you did not write; read what arrives, and turn auto-sync off if you want full control. Second, the Push to GitHub buttons upload your rules or notes to that repository. They need a GitHub personal access token pasted into the settings page and only work if you have write access. The token is saved in the extension's local storage on your computer. Leave it blank if you do not plan to push.

### Permissions and privacy

The extension asks for storage (to keep your rules), alarms (for the two-minute sync) and access to all sites (so it can download the two JSON files). It reads the page text only on `rdc.com` and `rdc.eu.com` addresses and does that inside your browser. The only network requests in the code are the downloads from GitHub and, if you press Push, the upload.

[Back to top](#mars-tools)

---

## 90 Days Date Helper

On a Look Back task you need today's date and the date 90 days ago. This extension puts both in a small box on the page so you do not have to count backwards on a calendar.

Download: [90_Days_Date_Helper.zip](90_Days_Date_Helper.zip) (version 1.3). Works in Chrome, Edge and other Chromium browsers.

### Install

1. Extract the zip.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on Developer mode.
3. Click Load unpacked and choose the `90_Days_Date_Helper` folder.
4. Reload the MARS page.

### How it works

The box appears only when the page text contains "Look Back". On any other page nothing shows, even though the extension is allowed to run everywhere.

It shows two lines: Today, and 90 Days Ago. The dates use your browser's regional format, so a computer set to US English shows month/day/year.

If the page contains "Firm Number: MS", the box shows a red "MS running" warning in place of the dates, so you will not see them on those pages.

### Using the box

- Drag it anywhere. It remembers the position.
- Pick a colour from the dropdown: Blue, Green, Purple or Dark. It remembers that too.
- Click ✖ to close it. It comes back the next time the page loads.

The extension has no toolbar popup and no settings page. The theme and position are saved by your browser for each website separately, so if you use more than one MARS address you may need to set them once on each.

[Back to top](#mars-tools)

---

## MARS Production Booster 5.0

Keyboard shortcuts for the clicks you repeat all day in MARS: reason codes on one grid, reason codes on every grid, Complete, and a few extras. It also checks the GRID Match count and has an address search helper.

Download: [V5.zip](V5.zip) (version 5.0). Works in Chrome, Edge and other Chromium browsers.

### Install

1. Extract the zip. You get a folder called `V5`.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on Developer mode.
3. Click Load unpacked and choose the `V5` folder.
4. Reload the MARS page.
5. Click the toolbar icon to open the settings popup. Pin the extension first if you cannot see it.

It runs on `rdc.com` and `rdc.eu.com` addresses.

### Shortcuts

Every shortcut can be switched off with its checkbox in the popup. Changes save as you click and apply on the page straight away.

Single grid: clicks the reason button on the grid, then the confirmation pop-up that follows.

| Keys | Reason code |
|---|---|
| Ctrl + Space | GEOG, or NAME if there is no GEOG button |
| Shift + Z | RISK |
| Shift + X | NMIS |
| Shift + S | DOB |
| Numpad + | DEF |

Bulk: clicks every visible matching button on the page, one after another, confirming each.

| Keys | Reason code |
|---|---|
| Alt + C | GEOG, or NAME if there is no GEOG button |
| Alt + Z | RISK |
| Alt + X | NMIS |
| Alt + S | DOB |
| Numpad * | IMAT |

Special:

| Keys | Action |
|---|---|
| Shift + C, or Numpad - | Selects No Match on every row that offers it, then applies NRSK to each |
| Shift + Space, or Numpad . | Clicks Complete |
| Shift + A | Types "Auto Escalate" where your cursor is. With no text box focused, it copies the phrase to the clipboard instead |
| Shift + W | Opens the address helper (below) |

### Click delay

The box at the top of the popup sets the pause, in seconds, between clicks and before a confirmation pop-up is clicked. The default is 0.10. If MARS misses clicks on a slow connection, raise it to 0.20 or 0.30. The smallest value allowed is 0.01.

### Address helper

Press Shift + W on a page that shows an address and a neon box opens with ready-made search links built from the address and the inquiry name on screen.

- TruePeopleSearch: copy a link by city and state, or by zip code.
- FastPeopleSearch: copy a link by city and state, or by zip code.
- Whitepages: open the city and state link in a new incognito window, or copy it.
- Google: search the name with the first address, with the first address in quotes, or with the full address. These open in a new tab.

Press Shift + W again, or click Close, to put it away. If no address is found on the page, you get an alert saying so.

For the incognito button to work, open the extension's Details page in `chrome://extensions` and turn on Allow in Incognito.

The links are only built and opened when you press a button. The name and address from the page go into those search URLs and nowhere else.

### GRID Match check

When the Inquiry Match Completion box opens, the extension compares Total GRID Match Count with Total Alerts plus Total No Match and shows an alert box if they differ. This is the same check as the standalone [GRID Match Validator](#mars-grid-match-validator), so do not run both.

### Known limitation

The shortcuts do not check whether you are typing. While they are switched on, a capital Z, X, S, C, A or W typed with Shift in a text box on a MARS page is taken as a shortcut instead of a letter (Shift + A inserts "Auto Escalate"). If you need to type those capitals, untick the matching shortcut in the popup first.

### Settings storage

Your choices are saved with `chrome.storage.sync`, so a browser signed in to the same Google account picks them up on another computer.

[Back to top](#mars-tools)

---

## Bulk Radio Selector (Bulk Rads)

On an inquiry match review page, every row has a pair of radio buttons: Alert and No Match. This extension selects one of them for every row at once, then helps you check the count before you complete.

Download: [bulk-rads-v1.2.1.zip](bulk-rads-v1.2.1.zip) (version 1.2.1). Works in Chrome, Edge and other Chromium browsers.

Use at your own risk. Look at the page after every bulk click; you are responsible for what you submit.

### Install

1. Extract the zip.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on Developer mode.
3. Click Load unpacked and choose the `bulk-rads-v1.2.1` folder.
4. Pin the extension to the toolbar if you want it one click away.

### How to use it

1. Open an inquiry match review page.
2. Click the extension icon. Two buttons appear: Alert (red) and No Match (green).
3. Click one. Every row that does not already have that choice selected gets it, and the popup says how many it changed ("Selected 38 items."). If nothing needed changing it says "No unchecked items found."
4. Click Complete on the page and read the numbers in the box before moving to the next page.

Rows that already have the right option are left alone, so pressing the button twice does no harm.

### The colour check

In the Complete box, the Total No Match number turns green or red once the page has more than 40 grids:

- Green when the number is a multiple of 40, or equal to the total number of grids on the page.
- Red for anything else.

On pages with 40 grids or fewer the number keeps its normal colour.

### Where it works

Only on `https://mars.rdc.com/mars/inquiry_match_review.html`. On other pages, including browser pages such as `chrome://extensions`, the popup tells you it cannot run there.

### What changed in 1.2.1

- Alert and No Match now pick the right option without re-clicking rows that are already set.
- A new popup with a live count of what was selected and an error message when something fails.
- The total record count is read from the page, and the colour check waits a moment after the page changes, which makes it lighter on slow machines.

[Back to top](#mars-tools)
