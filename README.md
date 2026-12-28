# Receipt Automation

Enters receipts from an Excel file into another Windows program by typing them, one record at a
time. The original Excel file is never changed. Runs on Windows 10 and 11.

## Install

Download `ReceiptAutomation.exe` from [the latest release](https://github.com/neriacohen300/receipt-automation/releases/latest), copy it to any folder and start it. Python is not needed. The program is not
signed, so Windows SmartScreen may ask once: choose *More info*, then *Run anyway*.

The program is in Hebrew if Windows is, otherwise in English. **Tools > עברית** / **English** switches at any time between runs. Names, initiatives, IDs and data are yours and are never translated. Log files and the history are always in English.

## Update

From version 1.10 on, the program updates itself. When a new version has been published, the button **Update to …**
appears at the top. It downloads the new version from GitHub, checks the developer's signature, tries whether it starts
on this computer and only then replaces the program. Nothing happens without a click and never during a run.
**Tools > Look for a new version** asks at once, **Tools > Go back to version …** restores the earlier one, and
Settings > General switches the automatic search off. The program must be in a folder you may write to, such as the
desktop, not in `Program Files`.

An antivirus program may hold a version it has never seen, sometimes for hours (Avast does this). The update then says so and the
present version stays in place. Try again later: the download is kept. Do not switch the antivirus program off.

**Trial versions:** Settings > General > *Also offer trial versions* shows a new version before everyone else gets it. Use
this only on the computer of the person who tries new versions. Once a version is approved, everyone is offered the same file.

By hand: close the program and replace `ReceiptAutomation.exe`. Settings, IDs, history and unfinished sessions of every
earlier version are taken over, and going back to an older version works too. Damaged settings are restored
from a second copy.

## Profiles

One profile holds everything for one kind of data: Excel columns, key sequence, delays, formats, initiative IDs
and history. Shortcuts and language are shared. If there is more than one, choose the profile at the top of the paper.

1. **Tools > Profiles > New profile…**: enter a name and start from a copy of a profile or from the original settings.
2. **Excel columns**: choose the column of each field. If the Excel file is already imported, the list shows its
   headers. Set fields you do not have to "Not in the file", use **Add field** for others, and choose a column
   for the completed marks (it may be empty).
   **Content** decides how a field is entered: *Text* as it is in Excel, *Date* in the format chosen under
   **Typing**, *Amount* as a number with its decimals. Dates and amounts are checked before the start, text is not.
3. **Key sequence**: put the keys and fields in the order of the destination, and tick **Submits** at every key
   that saves the record.
   Or let the program find out: click **Record…**, see below.
4. Use **Simulate** (in the full view), then **Test one record**.

### Record a key sequence

**Settings > Key sequence > Record…** (tick *Show all settings*) builds the sequence while you enter one receipt by hand:

1. Import the Excel file and set the Excel columns first, then click **Record…** and choose a row.
2. Click **Start recording**, click the first field of an empty record in the destination and press **F8**.
3. Type the values shown in the small window, with the keyboard only: no mouse, no pasting. Save the record.
4. When the cursor is back in the first field, press **F8** again and answer whether the receipt was saved. If it
   was, its row is marked, so no run enters it again. **ESC** cancels.
5. Check the steps, click **Use this sequence**, then **Save**.

Keys are only noted while the destination is in front, and are not stored. If you search the initiative by name (for
example F7, name, ENTER), the sequence can search too. If you type its ID, every initiative needs an ID.

### Another computer

**Tools > Profiles > Export profile…** saves the current profile with its IDs as a `.receiptprofile` file, and
**Import profile…** adds it on the other computer as a new profile. Shortcuts, history and the phone channel are not included.

The updated copy of another profile is named `<file>_<profile>_completed.xlsx`. The profile **Standard** cannot be
deleted. A deleted profile's file is kept in `%LOCALAPPDATA%\ReceiptAutomation\profiles\deleted`.

## Excel layout

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Completed | Receipt Number | Date (YYYY-MM-DD) | Initiative | Name | Amount |

This is the layout of the profile **Standard**; other profiles can read other columns. A header in row 1 is
recognised. The column for the marks (here A) may hold Excel checkboxes, TRUE/FALSE, Yes/No, כן/לא or ☐/☑.

## Use

The window works like an office typing machine. On the paper you read what is going on, with the keys below it you decide. The
red pointer on the scale between them shows how many receipts are done. A colour always means the same: red needs you, yellow is
where the program is typing, blue is what you wrote yourself. **Settings > General > Colours** offers light, dark or as in Windows.

### Simple view

1. **Choose file**, or drag the Excel file onto the window. Recent files are listed with what is left in them.
2. The paper shows how many receipts are ready. A red line such as **2 points to look at** appears if something needs attention,
   for example a missing ID.
3. **Start**, then click into the empty Receipt Number field of the destination and press **F8**.
4. **Stop** or **ESC** stops at once.

What is not needed every day is in the menus **File**, **Receipts** and **Tools**. If only a part of the file is selected in
the full view, the simple view says so. **Full view** at the top puts the rows, the initiatives and the log beside the paper.
The program remembers the view.

### Full view

1. **Choose file** and check the preview. A sign in the column *Done* shows how each row stands; a red one needs you, hover over it
   to see why. To correct a row, right-click it and choose **Correct…**, see below. If the last run ended early, the program offers
   at the start to go on with that file.
   To leave rows out, select them, right-click and choose **Do not enter…**. The program remembers this for the file; the Excel
   file itself is not changed.
2. Choose the starting row and the initiatives.
3. **Simulate** runs through all rows without sending anything.
4. **Test one record** enters a single real record. Check it in the destination, then answer the question.
5. **Receipts > Check for problems…**, or the red line on the paper, lists everything that could stop the run: missing IDs, which you can enter right there, rows
   with mistakes, which you can correct right there, rows in doubt, shortcuts taken by other programs, a locked output file, unusual
   dates or amounts, and receipt numbers missing in the sequence (1004, 1006). It also names donations that may be listed twice (same
   name, date and amount under another receipt number, in this file or in an earlier one) and values that seem to be in the wrong
   column, such as a name without letters or a date in another year than the rest. Red points must be solved. **Start** shows the list by itself if there is something to decide.
6. To end at a certain time, tick **Stop at** and set it. The record in progress is completed, then the run ends. A time that has
   passed today means tomorrow. It can also be changed during a pause. **Stop after** enters only so many receipts; **Start** goes on
   with the next ones.
7. **Start**, read the summary, then click into the empty Receipt Number field of the destination and
   press **F8**.
8. Mouse and keyboard have no effect while receipts are entered, so a click cannot put a value into the wrong field. Only the
   shortcuts, the volume keys and the program's own windows still react. During a pause and at the end everything works as usual.
   Settings > General switches this off. The floating bar shows the progress, the time left and when the run will be done. The estimate
   starts from your delays and corrects itself with the real speed. Pauses do not count.

| Shortcut | Action |
|---|---|
| F8 | Confirm the starting position (and each record, if that option is on) |
| F9 | Pause / resume |
| ESC | Stop immediately |

If a run stops, a window says what happened and what to do now, step by step. **Send a report…** in it sends the
technical details, without names, amounts or receipt numbers, to the phones that follow this computer. If another program came to the
front, its name is shown. **Help > Why it stopped…** counts the reasons of the last 30 days and says what helps.

**Help > How it works…** (F1) is a guide of two pages with pictures, to read or to print.

A **sound** tells when a run is finished or needs help. The call for help is repeated for up to two minutes, until someone touches the
mouse or keyboard. Settings > General switches it off.

**Faster: Tools > Speed test…** enters up to 10 real receipts with shorter delays. Check them in the destination, then keep the new speed or go
back. Nothing in the settings changes before you decide. Settings > Speed shows each delay. The program also shows how much typing was
saved; the time for one receipt typed by hand is an estimate you can set under Settings > General.

The updated copy is saved next to the original as `<name>_completed.xlsx`.

## Amounts in dollars

If the file has amounts with a dollar sign, the paper shows a box: **Convert dollars to shekels**. The program then enters the
amount in shekels, at the representative rate of the Bank of Israel for the date of each receipt. On a day without a rate, such as a
Saturday or a holiday, it is the last one before. The paper and the start window show the rate, the preview shows the shekels. The
choice is remembered for the profile. **Receipts > Find a receipt…** shows both amounts afterwards.

- It does not matter whether the sign is typed (`$100`) or belongs to the number format of the cell. Dollars of other countries
  are not converted; such a row is left out and named.
- Without the box, `$100` is entered as 100, and the program says so before the start.
- Rates come from the public service of the Bank of Israel over the internet; only the dates are sent. Known rates are kept. If a
  rate is not known, the receipt is left out until it is. The program never guesses.
- Your Excel file and its updated copy keep the dollar amounts. What was entered keeps the rate it was entered with.

## Correct a row

Right-click a row, choose **Correct…** and change the value. The Excel file itself is not changed. Corrected values are blue in the
preview, are typed from then on, are remembered for this file and are also written into the updated copy. **As in Excel** removes
them. Rows that were entered or are in doubt cannot be corrected.

If the row is changed in Excel afterwards, the correction is not used any more, and the program says so before the start. A
new file with the same name never gets the corrections of the old one.

## Summary, search and monthly report

After **Start**, a summary shows how many receipts were entered, how long it took, and the total amount for each initiative and
overall. It can be printed or saved. Compare it with the destination. Rows in doubt are listed separately and not counted. **Receipts > Totals of this file…**
opens it again and can also show all rows marked as entered in the file.

**Compare with the destination…** in the summary finds a difference. Type the total that the destination shows, for everything or for
one initiative. If it is not the same, the program looks for what explains it, for example a single receipt with exactly the
missing amount. These are hints to look at; nothing is changed.

**Receipts > Find a receipt…** finds a receipt by number, name, initiative or amount and shows when it was entered and from which file.

**Receipts > Monthly report…** lists the receipts and amounts of a month for each initiative, by the day of entry or by the date on the receipt, to print
or to save as PDF. It contains what the program entered, not what was typed by hand.

## Backup

Once a week the program saves its settings, IDs, profiles and history as a ZIP file. The last 8 are kept. **Choose a folder on a USB drive
or in a cloud folder** under Settings > General: a copy on the same computer does not help if that computer breaks. The files contain names and
amounts, so keep them private.

On a new computer: install the program, then **Tools > Backup > Restore from a backup…**. Receipts entered after the backup was made
are unknown to the program then and could be entered twice, so compare with the destination first. The data that was there before is kept in
`before_restore`.

## Phone messages

Free, through the app **ntfy** (Android and iPhone), without an account. **Settings > Phone messages**:

1. Install ntfy on the phone, tap **+** and enter the channel name shown in the settings.
2. Click **Send a test message**.
3. Tick **Send a message to my phone…** and save.

You get a message when a run stops because of an error, pauses by itself or finishes, not when you press ESC or F9,
and one after every 100 records with the time left (adjustable). If the program gives no sign of life for 20 minutes
during a run, for example because the computer turned off, ntfy sends a warning. The messages contain only the row number
and the counts. Anyone who knows the channel name can read them.

**A summary of the day at …** tells in the evening how many receipts were entered, how often a run stopped and why. It waits at ntfy,
so it arrives even if the computer is off by then. There is none on days on which nothing was entered.

To follow someone else's computer, enter its channel name in ntfy on your own phone. The phone can only read: it cannot
control the program.

## What the statuses mean

| Status | Meaning |
|---|---|
| Entered | Both ENTERs were sent and the destination returned to its main window. The destination sends no confirmation, so the program cannot know more than that: compare the totals at the end. Ticked in the updated file. |
| Confirmed by operator | You checked that it was saved. Ticked. |
| Needs review | Stopped after the first ENTER. It may or may not be saved. Never repeated automatically. |
| Aborted / Failed | Stopped before submission. Clear the partly entered record in the destination. |

For *Needs review*, look the receipt up in the destination, then open **Receipts > Check for problems** and say what
you found.

### A receipt number that was entered before

The program does not enter a receipt number twice by itself. If you change a row in Excel after it was entered, or the receipt is
in another file as well, the row waits, and **Receipts > Check for problems** shows what was entered and what the row says now.

- **You corrected a name or an amount:** correct it in the destination too. The program never changes what is already there.
- **The receipt number is wrong:** correct the row.
- **It is really another receipt:** press **Decide…** and tick it. What you do not tick is left out from now on.

If numbers start again every year, a receipt of another year counts as a new one when its name and amount are different too.

## Good to know

- **Date:** the date of each row is typed into both fields after the receipt number, as day/month/year.
  Settings > Typing offers other formats; the start screen shows how the first date will be typed.
- The run stops before submitting if a search leaves the number of another initiative in the field, or
  if the destination opens a message after a number was entered.
- **Your own IDs:** type the ID next to an initiative (for example 461 for Food Bank) and the program
  enters it directly, without F3 and without a search. IDs are saved on this computer and used for every
  file. The start screen lists them: check them, because the destination may not reveal a wrong one.
- **After an ID** no TAB is sent, because the destination jumps to the next field by itself. If the name
  ends up in the initiative field, switch that option off in Settings > Typing.
- **Initiatives without an ID** are searched. The first time an initiative occurs in a run it is searched by name, and the
  number the destination shows (such as 461) is remembered. After that the number is typed without a
  search. Every run starts with an empty list, so *Test one record* always searches. The Details column
  shows which number was remembered or entered for each row. Check it after the first search.
- **Numpad ENTER:** the program sends the regular ENTER. If the destination needs the one on the
  numeric keypad, open Settings > Key sequence and choose `numpad enter` in the ENTER steps (13 is the
  initiative search, 19 and 20 submit the record). Each step can be set separately.
- The computer is kept awake during a run (Settings > General). While a run is paused, the screen may turn off.
- If keys arrive too fast, raise the delays in Settings > Speed.
- Speed, Typing, Shortcuts, Excel columns and Key sequence appear in the settings after ticking *Show all settings*.
- If another program has reserved a key such as F3, the start is refused with an explanation.
- If the destination runs as administrator, this program must too.
- Rows entered earlier are recognised when the file is imported again, also if rows were added, removed or sorted since.
- Missing receipt numbers are only looked for if most numbers of the file follow each other. Jumps of more than 100 count as
  another receipt book, and numbers entered from other files are not missing.
- The typeface is a changed version of Miriam Libre by Michal Sahar, used under the SIL Open Font License 1.1.

Settings, history, logs and backups are in `%LOCALAPPDATA%\ReceiptAutomation`. They contain names and
amounts from your files. The history prevents duplicates, so do not delete it between runs.

**Names and amounts are deleted after a year**, a whole month at a time: from the history and its copies, from the logs, and with the
copies of Excel files that the program makes before each run. Receipt numbers, dates, initiatives and results stay, so nothing is
entered twice, and the monthly report keeps its totals. A receipt can then only be found by its number. Your Excel files and the
updated copies are never deleted, and the weekly backups contain the old names until 8 newer ones have been written. Settings > General offers
two years or never.
