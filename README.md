# Receipt Automation

Enters receipts from an Excel file into another Windows program by typing them, one record at a
time. The original Excel file is never changed. Runs on Windows 10 and 11.

## Install

Download `ReceiptAutomation.exe` from [the latest release](https://github.com/neriacohen300/receipt-automation/releases/latest), copy it to any folder and start it. Python is not needed. The program is not
signed, so Windows SmartScreen may ask once: choose *More info*, then *Run anyway*.

The program is in Hebrew if Windows is, otherwise in English. The button at the top (**עברית** / **English**)
switches at any time between runs. Names, initiatives, IDs and data are yours and are never translated. Log files and the history are always in English.

## Update

From version 1.10 on, the program updates itself. When a new version has been published, the button **Update to …**
appears at the top. It downloads the new version from GitHub, checks the developer's signature, tries whether it starts
on this computer and only then replaces the program. Nothing happens without a click and never during a run.
**More > Look for a new version** asks at once, **More > Go back to version …** restores the earlier one, and
Settings > Behaviour switches the automatic search off. The program must be in a folder you may write to, such as the
desktop, not in `Program Files`.

An antivirus program may hold a version it has never seen, sometimes for hours (Avast does this). The update then says so and the
present version stays in place. Try again later: the download is kept. Do not switch the antivirus program off.

**Trial versions:** Settings > Behaviour > *Also offer trial versions* shows a new version before everyone else gets it. Use
this only on the computer of the person who tries new versions. Once a version is approved, everyone is offered the same file.

By hand: close the program and replace `ReceiptAutomation.exe`. Settings, IDs, history and unfinished sessions of every
earlier version are taken over, and going back to an older version works too. Damaged settings are restored
from a second copy.

## Profiles

One profile holds everything for one kind of data: Excel columns, key sequence, delays, formats, initiative IDs
and history. Shortcuts and language are shared. Choose the profile at the top of the window.

1. **Profiles > New profile…**: enter a name and start from a copy of a profile or from the original settings.
2. **Excel columns**: choose the column of each field. If the Excel file is already imported, the list shows its
   headers. Set fields you do not have to "Not in the file", use **Add field** for others, and choose a column
   for the completed marks (it may be empty).
   **Content** decides how a field is entered: *Text* as it is in Excel, *Date* in the format chosen under
   **Behaviour**, *Amount* as a number with its decimals. Dates and amounts are checked before the start, text is not.
3. **Key sequence**: put the keys and fields in the order of the destination, and tick **Submits** at every key
   that saves the record.
   Or let the program find out: click **Record…**, see below.
4. Use **Simulate**, then **Test one record**.

### Record a key sequence

**Settings > Key sequence > Record…** builds the sequence while you enter one receipt by hand:

1. Import the Excel file and set the Excel columns first, then click **Record…** and choose a row.
2. Click **Start recording**, click the first field of an empty record in the destination and press **F8**.
3. Type the values shown in the small window, with the keyboard only: no mouse, no pasting. Save the record.
4. When the cursor is back in the first field, press **F8** again and answer whether the receipt was saved. If it
   was, its row is marked, so no run enters it again. **ESC** cancels.
5. Check the steps, click **Use this sequence**, then **Save**.

Keys are only noted while the destination is in front, and are not stored. If you search the initiative by name (for
example F7, name, ENTER), the sequence can search too. If you type its ID, every initiative needs an ID.

### Another computer

**Profiles > Export profile…** saves the current profile with its IDs as a `.receiptprofile` file, and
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

1. **Import Excel** and check the preview. Hover over a row marked ⚠ to see why. To correct a row, right-click it and choose
   **Correct…**, see below. If the last run ended early, the program offers at the start to go on with that file.
2. Choose the starting row and the initiatives.
3. **Simulate** runs through all rows without sending anything.
4. **Test one record** enters a single real record. Check it in the destination, then answer the question.
5. **Check for problems** lists everything that could stop the run: missing IDs, which you can enter right there, rows
   with mistakes, which you can correct right there, rows in doubt, shortcuts taken by other programs, a locked output file, unusual
   dates or amounts, and receipt numbers missing in the sequence (1004, 1006). Red points must be solved. **Start** shows the list by itself if there is something to decide.
6. To end at a certain time, tick **Stop at** and set it. The record in progress is completed, then the run ends. A time that has
   passed today means tomorrow. It can also be changed during a pause.
7. **Start**, read the summary, then click into the empty Receipt Number field of the destination and
   press **F8**.
8. Leave mouse and keyboard alone while it runs. The floating bar shows the progress, the time left and when
   the run will be done. The estimate starts from your delays and corrects itself with the real speed. Pauses
   do not count.

| Shortcut | Action |
|---|---|
| F8 | Confirm the starting position (and each record, if that option is on) |
| F9 | Pause / resume |
| ESC | Stop immediately |

If a run stops, a window says what happened and what to do now, step by step. **Send a report…** in it sends the
technical details, without names, amounts or receipt numbers, to the phones that follow this computer.

**Faster:** Settings > Timing shows which delays may be worth lowering and how much time that saves. The program never
changes them by itself. The card *Progress* shows how much typing was saved; the time for one receipt typed by hand
is an estimate you can set under Settings > Behaviour.

The updated copy is saved next to the original as `<name>_completed.xlsx`.

## Correct a row

Right-click a row, choose **Correct…** and change the value. The Excel file itself is not changed. Corrected values are blue in the
preview, are typed from then on, are remembered for this file and are also written into the updated copy. **As in Excel** removes
them. Rows that were entered or are in doubt cannot be corrected.

If the row is changed in Excel afterwards, the correction is not used any more, and the program says so before the start. A
new file with the same name never gets the corrections of the old one.

## Totals

After **Start**, a window shows how many receipts were entered and their total amount, for each initiative and
overall. Compare it with the destination. Rows in doubt are listed separately and not counted. **Totals…** above the
log opens it again and can also show all rows marked as entered in the file.

## Phone messages

Free, through the app **ntfy** (Android and iPhone), without an account. **Settings > Phone messages**:

1. Install ntfy on the phone, tap **+** and enter the channel name shown in the settings.
2. Click **Send a test message**.
3. Tick **Send a message to my phone…** and save.

You get a message when a run stops because of an error, pauses by itself or finishes, not when you press ESC or F9,
and one after every 100 records with the time left (adjustable). If the program gives no sign of life for 20 minutes
during a run, for example because the computer turned off, ntfy sends a warning. The messages contain only the row number
and the counts. Anyone who knows the channel name can read them.

**A summary of the day at …** tells in the evening how many receipts were entered and how often a run stopped. It waits at ntfy,
so it arrives even if the computer is off by then. There is none on days on which nothing was entered.

To follow someone else's computer, enter its channel name in ntfy on your own phone. The phone can only read: it cannot
control the program.

## What the statuses mean

| Status | Meaning |
|---|---|
| Submitted (unconfirmed) | Both ENTERs were sent and the destination returned to its main window. It did **not** confirm the record. Ticked in the updated file. |
| Confirmed by operator | You checked that it was saved. Ticked. |
| Needs review | Stopped after the first ENTER. It may or may not be saved. Never repeated automatically. |
| Aborted / Failed | Stopped before submission. Clear the partly entered record in the destination. |

For *Needs review*, look the receipt up in the destination, then right-click the row and choose what
you found.

## Good to know

- **Date:** the date of each row is typed into both fields after the receipt number, as day/month/year.
  Settings > Behaviour offers other formats; the start screen shows how the first date will be typed.
- The run stops before submitting if a search leaves the number of another initiative in the field, or
  if the destination opens a message after a number was entered.
- **Your own IDs:** type the ID next to an initiative (for example 461 for Food Bank) and the program
  enters it directly, without F3 and without a search. IDs are saved on this computer and used for every
  file. The start screen lists them: check them, because the destination may not reveal a wrong one.
- **After an ID** no TAB is sent, because the destination jumps to the next field by itself. If the name
  ends up in the initiative field, switch that option off in Settings > Behaviour.
- **Initiatives without an ID** are searched. The first time an initiative occurs in a run it is searched by name, and the
  number the destination shows (such as 461) is remembered. After that the number is typed without a
  search. Every run starts with an empty list, so *Test one record* always searches. The Details column
  shows which number was remembered or entered for each row. Check it after the first search.
- **Numpad ENTER:** the program sends the regular ENTER. If the destination needs the one on the
  numeric keypad, open Settings > Key sequence and choose `numpad enter` in the ENTER steps (13 is the
  initiative search, 19 and 20 submit the record). Each step can be set separately.
- The computer is kept awake during a run (Settings > Behaviour). While a run is paused, the screen may turn off.
- If keys arrive too fast, raise the delays in Settings > Timing.
- If another program has reserved a key such as F3, the start is refused with an explanation.
- If the destination runs as administrator, this program must too.
- Rows submitted earlier are recognised when the same file is imported again.
- Missing receipt numbers are only looked for if most numbers of the file follow each other. Jumps of more than 100 count as
  another receipt book, and numbers entered from other files are not missing.

Settings, history, logs and backups are in `%LOCALAPPDATA%\ReceiptAutomation`. They contain names and
amounts from your files. The history prevents duplicates, so do not delete it between runs.
