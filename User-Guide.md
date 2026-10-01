# User Guide

This page lists **every screen and control**. Feature summaries: [[Features]]. Install: [[Installation]].

On assignment-style cards (Home, Assignments, Calendar, course pages):

- **Border color** = how soon it is due (overdue, today, 3 days, this week, later).
- **Fill color** = which course.
- **Click** a card = open its detail page.
- Gray cards are submitted or finished.
- The countdown updates while the window is open.

**Mark as submitted** and **Ignore** are local. They do not submit a file or change Blackboard.

---

## Login

Shown when you open the app.

| Control | What it does |
|---|---|
| **School URL** | Blackboard site, for example `https://shs.blackboardchina.cn`. |
| **Username** | Your Blackboard username. Saved for next time. |
| **Password** | Hidden. Not saved. |
| **Sign in** | Starts sign-in and the loading screen. |
| **Open saved dashboard** | Shown only when this copy already has a saved snapshot. Opens that snapshot without signing in again. |
| Note under the button | Sign-in errors, such as a wrong password or a missing Edge install. |

---

## Loading

Shown during sign-in and **Refresh**.

| Control | What it does |
|---|---|
| Progress bar + percent | How far the fetch has gotten. |
| Status line | What it is doing now. |
| Counts | Courses, folders, and files read so far, once those numbers exist. |
| **Latest** | The item it just read. |
| Log | The last few status lines. |
| **Cancel** | Stops the fetch. During sign-in you return to the login screen. During refresh the previous snapshot stays. |

---

## Top bar (after sign-in)

| Control | What it does |
|---|---|
| **Home** | Week overview. |
| **Assignments** | Work list. A red badge shows how many items are still to do. Hidden when the count is 0. The badge fits up to four digits. |
| **Ignored** | Assignments you hid. |
| **Grades** | Scores and work waiting for a grade. |
| **Contents** | Course files. |
| **Calendar** | List, week, or month. |
| **Settings** | Page size, colors, Google Calendar. |
| Date text | When the snapshot was last fetched. |
| Your name | Profile name from Blackboard, when it loaded. |
| **Refresh** | Reloads from Blackboard. |
| **Log out** | Returns to the sign-in page. Username and URL stay saved. |

A thin bar under the top bar moves while Refresh is running.

There is no Submitted tab. Submitted work is a group on Assignments.

---

## Left sidebar (“Your courses”)

| Control | What it does |
|---|---|
| **Search courses** | Filters the list as you type (name, term, instructor). |
| **Activity** | **Any activity**, **Past 1 week**, **1 month**, **3 months**, **6 months**, **1 year**. |
| **New** | Dialog: filter name + a checkbox per course. **Save** creates the filter and turns it on. **Cancel** closes it. A name and at least one course are required. |
| Filter chip | Click the name to turn that list on or off. |
| **×** | Asks **Delete filter?** **Cancel** or **Delete**. |
| **Hide assignments outside this filter** | Home, Assignments, Grades, Contents, and Calendar hide items from courses that are filtered out. |
| **Next launch, only load this filter** | The next Refresh fetches only the courses in the active filter. Uncheck it to load everything on the next refresh. |
| Course row | Opens that course page. |

---

## Home

| Control | What it does |
|---|---|
| Error banners | Shown when a slice failed (profile, deadlines, grades, courses, refresh). |
| Deadline legend | Explains border colors, course fill, and event chips. |
| **Upcoming this week** | Deadline cards. Click one for its detail. Empty text: “No deadlines this week.” |
| **Recent grades** | Colored with that course’s fill and border. Click a row for the assignment or the course. |

---

## Assignments

Soonest due dates are first. Items with no date are last.

| Control | What it does |
|---|---|
| **Old assignments** | **Load all assignments**, or skip work due more than 1 week, 1 month, 3 months, 6 months, or 1 year ago, or **Skip due before a date**. The date box appears when you pick that last option. The next refresh does not load skipped items. Widening the window after a refresh that already dropped them needs another refresh. |
| **Search assignments** | Filters by title or course as you type. |
| **Select** / **Done selecting** | Shows a checkbox on each card. |
| **Select all** | Checks every visible card. |
| **Mark submitted (N)** | Local submitted mark on the checked items that are not already submitted. |
| **Ignore selected (N)** | Hides the checked items. |
| **Mark late as submitted (N)** | Asks **Mark late assignments as submitted?** **Cancel** or **Mark submitted**. Marks every overdue to-do item that passes the old-assignment and course filters. |
| **Undo not due yet** | Clears your local submitted mark on items that are not due yet. |
| **To do** folder | Expand or collapse work that is not submitted. |
| **Submitted** folder | Expand or collapse submitted work. Those cards are gray. The counter does not say overdue. It shows **Submitted**, the time WhiteBoard recorded when you marked it in the app, and how long it has been since the deadline. |
| Checkmark (**Mark submitted**) | Local mark for that one card. |
| **Open** | Opens that Blackboard page in a WhiteBoard window. Sits beside Mark submitted and Ignore. |
| Undo (**Undo**) | Removes your local mark. A real Blackboard submission stays submitted. |
| Eye-off (**Ignore**) | Hides that assignment. |
| Card | The name, date, and course are on their own lines, larger than the countdown. Click the card, not a button, to open the detail page. |

---

## Ignored

| Control | What it does |
|---|---|
| Search and **Old assignments** | Same as Assignments. |
| **Select** / **Select all** | Multi-select. |
| **Restore selected (N)** | Puts the checked items back on Assignments. |
| **Open** | Opens that Blackboard page in a WhiteBoard window. |
| Restore icon | Restores that one item. |
| Card | Click → detail page. |

---

## Assignment detail

| Control | What it does |
|---|---|
| **Back** | Returns to Assignments. |
| **Back to calendar** | Shown when you opened the item from the calendar. Returns to the same list, week, or month. |
| Title, date, course, countdown, status chip | The name, date, and course are larger and sit above the countdown. |
| **Open**, **Mark submitted**, **Ignore** | Same three buttons as on the assignment list. |
| Description | Shown when Blackboard provided text. |

**Not in the saved dashboard:** the item is missing from this snapshot. Use Refresh.

---

## Document window

Opened by **Open** on an assignment or a file.

Each **Open** adds a tab in one shared window. The tab title is the item name. Closing the last tab closes that window. If a page falls back to the Blackboard home page, WhiteBoard opens the item again.

---

## Course page

| Control | What it does |
|---|---|
| Score ring | Posted score for the course, when Blackboard has one. |
| Upcoming work | Assignment cards for this course. |
| Grades | Title and score. |

**No course data:** the course is not in this snapshot.

---

## Grades

| Control | What it does |
|---|---|
| **Search grades** | Filters by title, course, score, or feedback. |
| Course bars | Percent for each visible course. |
| **Graded** | Expand or collapse posted scores. |
| **Submitted, not graded** | Expand or collapse work waiting for a score. |
| **View feedback** | Opens the note for that grade. **Close** dismisses it. |
| Previous / Next | Shown when a folder has more rows than the page size. |

---

## Contents

File **names** load with Refresh. **Bytes** download only when you choose Download.

| Control | What it does |
|---|---|
| **Tree** | Nested list. Chevron expands a course or folder. |
| **Folder** | One folder at a time, with a breadcrumb. |
| **Columns** | Side-by-side columns. |
| **Search** | Folder name, file name, or extension (`pdf` or `.pdf`). Folders in the results can be opened in place. |
| **Download** | Enabled when something is selected. One file opens a Save dialog. Several files ask for a folder. A bar shows progress. |
| **Open** | Opens the selected file’s Blackboard page in the document window. |
| Checkbox on a file | Select or clear it. |
| Checkbox on a folder | Select or clear every file under it. |
| Open icon on a row | Opens that one file. |
| Previous / Next | Pages the list. The page size is set in Settings. |

Respects the sidebar filter when **Hide assignments outside this filter** is on.

---

## Calendar

| Control | What it does |
|---|---|
| **List** / **Week** / **Month** | List is a day-by-day agenda, soonest first. Week and month are Monday-first grids. |
| **Today** | Jumps to today. |
| **‹** / **›** | List: move by the selected day range. Week: previous or next week. Month: previous or next month. |
| **7 days** / **14 days** / **30 days** | List view only. How far ahead to show. |
| **Hide events** | Hides meetings and other items that are not assignments or tests. |
| **Undo not due yet** | Same as on Assignments: clears local submitted marks on items that are not due yet. |
| Item card or chip | Click → assignment detail, with **Open**, **Mark submitted**, and **Ignore**. **Back to calendar** keeps this view and month. Gray = finished assignment. |
| Previous / Next | List view, when the range has more rows than the page size. |

---

## Settings

| Control | What it does |
|---|---|
| **Font** | Segoe UI, Calibri, Candara, Constantia, Cambria, Georgia, Verdana, Trebuchet MS, or Arial. |
| **Blackboard base URL** | The URL from sign-in. Shown so you can check it. Change it on the sign-in page. |
| **Show 10 / 20 / 50 at once** | How many rows appear before Previous / Next. More than 20 can make the app lag. |
| Deadline **Change** | Pick a border color for Overdue, Due today, Within 3 days, This week, or Later. |
| **Reset deadline colors** | Restores the built-in border colors. |
| Course **Change** | Pick that course’s color. |
| **Reset** on a course | Back to the automatic color. |
| **Reset course colors** | Clears every custom course color. |
| **Update the WhiteBoard calendar after each refresh** | When checked, Refresh also updates Google Calendar. |
| **Sign in to Google** | Browser sign-in. WhiteBoard already has the Google client, so you do not paste an ID or secret. |
| **Sync now** | Updates the calendar named WhiteBoard without a full Blackboard refresh. |
| **Sign out** | Forgets the Google sign-in. |

---

## Dialogs

### Mark late assignments as submitted?

**Cancel** or **Mark submitted**. The count is how many overdue to-do items will be marked.

### New course filter

**Filter name**, course checkboxes, **Cancel**, **Save**.

### Delete filter?

**Cancel** or **Delete**.

### Color

Choose a swatch or type a hex color. **Cancel** closes the dialog. **Use this color** saves it.

---

## If something goes wrong

| Symptom | What to try |
|---|---|
| The window will not open | Install Microsoft Edge, then open WhiteBoard again. |
| Empty lists after you have been away | Click **Refresh**. If that fails, **Log out** and **Sign in**. |
| An assignment opens the school home page | Update to the current Windows setup. **Open** should stay on the assignment, forum, or course. |
| A mark disappeared after filtering a course | Update to the current setup, then mark it again. Later filter changes keep the mark. |
| Old assignments are missing | Set **Old assignments** to **Load all assignments**, then **Refresh**. |
| Download fails | Stay signed in and try again. |
| The wrong courses appear | Set Activity to **Any activity**, turn off the filter chip, uncheck **Next launch, only load this filter**, then Refresh. |
