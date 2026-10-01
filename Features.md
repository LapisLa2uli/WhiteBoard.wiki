# Features

How to reach each capability. For every control, see [[User Guide]].

## Sign in and session

**What it does.** Signs in to your school's Blackboard site and loads courses, deadlines, assignment links, submission status, grades, and course files.

**How to access.** Launch WhiteBoard. The sign-in card is the first screen.

**Related.** **Refresh** reloads data. **Log out** returns to the sign-in page. The password is not written to disk. Username and school URL are.

## Home

**What it does.** This week at a glance: upcoming deadlines, plus recent grades.

**How to access.** Top bar → **Home**.

**Related.** Click a row for details. The card border is how soon it is due. The fill is the course. Recent grades use that same course color.

## Course list (left sidebar)

**What it does.** Lists your courses, with search, an activity window, and named course filters.

**How to access.** Always visible after sign-in, on the left.

**Related**

- **Activity:** keep courses with recent activity in the past week, month, 3 months, 6 months, year, or any time.
- **New** filter: name the list and check courses. Click a chip to turn it on or off. **×** deletes it after you confirm.
- **Hide assignments outside this filter:** Home, Assignments, Grades, Contents, and Calendar hide work from courses that are filtered out.
- **Next launch, only load this filter:** the next Refresh fetches those courses only.

## Course page

**What it does.** One course: a score ring when Blackboard has one, upcoming work, and grades.

**How to access.** Click a course in the left list.

## Assignments

**What it does.** To-do work and a foldable **Submitted** group. Soonest due dates come first. A red badge on the tab counts items still to do.

**How to access.** Top bar → **Assignments**.

**Related.** Search by title. **Old assignments** can skip work due a long time ago, or before a date. **Mark late as submitted** asks you to confirm, then marks every overdue to-do item. Each card has **Open**, **Mark submitted**, and **Ignore**. Ignore and Mark as submitted are local only. A title that mentions a holiday is still an assignment when the course file is homework with a due date and a submission page.

Submitted cards do not count as overdue. They show that the work was submitted, the time WhiteBoard recorded if you marked it in the app, and how long it has been since the deadline.

## Ignored

**What it does.** Assignments you hid. Restore one or several.

**How to access.** Top bar → **Ignored**.

## Assignment detail

**What it does.** Title, due time, countdown, description when Blackboard sent one, and **Open**.

**How to access.** Click an assignment card. **Open**, **Mark submitted**, and **Ignore** are on the card. **Back** returns to the list you came from. From the calendar, that button is **Back to calendar** and keeps the same list, week, or month. **Open** shows the Blackboard page in a WhiteBoard window. It stays on that assignment, test, or discussion instead of the school home page.

## Grades

**What it does.** A bar for each course, then **Graded** and **Submitted, not graded**.

**How to access.** Top bar → **Grades**. Search filters the rows. **View feedback** opens the note when one exists.

## Contents

**What it does.** Browse course files. Names load with Refresh. The file itself downloads only when you click **Download**.

**How to access.** Top bar → **Contents**.

**Related.** **Tree**, **Folder**, and **Columns**. The search box matches a folder name, a file name, or an extension such as `pdf`. **Open** shows the Blackboard page in a WhiteBoard window.

## Calendar

**What it does.** Assignments, tests, and other Blackboard events in a list, week, or month. The list is soonest first. Completed assignments are gray.

**How to access.** Top bar → **Calendar**. **List / Week / Month**. In list view, **7 / 14 / 30 days**. **Hide events** drops meetings and other non-assignment items. Opening an assignment and choosing **Back to calendar** returns to this same view and month.

## Settings

**What it does.** Font, page size, deadline colors, course colors, and Google Calendar.

**How to access.** Top bar → **Settings**.

**Related.** **Font** is Segoe UI, Calibri, Candara, Constantia, Cambria, Georgia, Verdana, Trebuchet MS, or Arial. Page size is 10, 20, or 50. More than 20 on one page can make the lists lag. **Sign in to Google** uses the client built into WhiteBoard. You do not paste an ID. After you sign in, Refresh updates a calendar named WhiteBoard. Finished work is removed there.

## Shortcuts

**What it does.** A Desktop icon and a Windows Search (Start menu) shortcut.

**How to access.** The Windows setup asks for each one. A source run (`python run.py`) creates both.

## Privacy and local data

| Stored | Where |
|---|---|
| Username, URL, filters, ignored items, local submitted marks, colors | `%USERPROFILE%\.whiteboard_slim\settings.json` |
| Last snapshot (courses, grades, file names) | `%USERPROFILE%\.whiteboard_slim\snapshot.json` |
| Password | Not saved |

The previous app used `~/.blackboard_dashboard`. WhiteBoard does not read that folder.
