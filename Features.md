This page describes everything Kanb does, grouped by area. The
[README](https://github.com/Jadepat-C/kanb#readme) gives a shorter overview.

**Contents:** [Boards and cards](#boards-and-cards) · [Views](#views) · [Collaboration](#collaboration) ·
[Import and export](#import-and-export) · [People and departments](#people-and-departments) ·
[Accounts and sign-in](#accounts-and-sign-in) · [Administration](#administration) · [Platform](#platform)

## Boards and cards

### Columns
- Drag-and-drop columns with work-in-progress (WIP) limits, folding and one-click sorting.
- **Bin columns:** chosen in Board settings. Cards left without activity in a bin column are archived, or permanently
  deleted, after a period you set (1 day to 1 year; 30 days by default). The period starts when the column becomes a
  bin.

### Cards
- A Markdown description that renders as you type, checklists, attachments, comments, labels, assignees, colours,
  a 1–3 star priority, start and due dates, and custom statuses (one of which can mark a card as done).
- A card **owner**, separate from its assignees, and optional **auto-assignment** of new cards to their creator or to
  chosen people.
- **Dependencies** ("waits for"), with a warning when a card is scheduled before the card it waits for.
- **Column–status links:** a column can be linked to one or more statuses, so moving a card sets its status and
  changing its status moves it. When more than one applies, Kanb asks which to use.
- Three tabs under the description: **Activity** (comments and history), **Timesheet** and **Details** (colour,
  creation and change dates, archive and delete).
- In-app previews for images, PDF, Word, Excel, PowerPoint, Markdown, text, audio and video. Files never leave your
  server.

### Time tracking
- An estimate per card, a timer (one running at a time, shown in the header) and time entered by hand.
- Every entry is listed on the Timesheet tab in a table with resizable columns, and can be corrected afterwards.
- Totals appear on the card, per person in Analytics and in the CSV export.
- Board roles control who can see everyone's time, log time, set estimates and correct other people's entries.

### Archive
- Cards, columns and boards can be archived and restored, or deleted permanently.
- Archived cards open read-only, with their history, timesheet and files, for roles with **View the archive** (every
  role by default).

### Working with many cards
- Select several cards (Ctrl/⌘-click or Shift-click, or **Select** in a card's menu on phones) and move, label,
  assign, date, prioritise, watch or archive them together.
- Board and card templates, and recurring cards (daily, weekly or monthly).

## Views

- **Board**, **Calendar** (month and week) and **Gantt** views for every board, plus a calendar across all of your
  boards. The view is chosen from the dropdown in the board's title bar.
- **Filters:** narrow the cards by assignee ("Assigned to me"), label, status, priority and due date. Under **Whose
  cards** you can also search the board's members and pick one or more: a card matches when any of them is assigned or
  the owner. The last 5 people you picked on a board are offered when you click the empty search box (stored in your
  browser, per board).
- **Swimlanes:** split the board into rows by assignee, label, priority, status or department; each person chooses
  their own. Dragging a card to another lane reassigns, relabels or reprioritises it, and cards can be added directly
  to a lane.
- Cards can be dragged between days on the calendar, and bars moved or resized on the Gantt chart.
- **My day**, on the boards page: your overdue cards, what is due today and in the coming days, and what you have
  started, across every board. Cards can be ticked off from there; Profile → My day controls what it shows.
- **Search:** Ctrl+K searches every board and card you can see. Hovering a card shows a preview.
- **Recent cards:** before you type, Ctrl+K lists the 5 cards you opened last across all boards. On a board, clicking
  the filter box lists the 5 you opened last on that board. The list is kept on your account (the latest 50), so it
  is the same on every device, and it never shows archived cards or boards you've left.
- **Analytics** for each board, for roles with **View analytics** (Owner and Admin by default), for any period from
  the last 7 to 365 days. The built-in dashboard shows:
  - open, finished and overdue cards, the on-time rate, and lead and cycle time (median and 85th percentile);
  - cards created and finished per week, a burn-up, and cards per column over time (cumulative flow);
  - what is coming due in the next weeks, and how old the open cards are in each column;
  - work per column against its WIP limit, and stale and blocked cards;
  - each person's workload and what they finished each week, and breakdowns by label, status and priority;
  - how long each finished card took, as a dot per card (click one to open the card).
- **Custom dashboards:** roles with **Manage analytics** (Owner and Admin by default) arrange the board's dashboard
  that everyone sees: reorder charts by dragging or with arrows, make them half or full width, remove them, or reset
  to the built-in layout. Anyone with View analytics can also add **My charts**, which only they see.
- **Chart builder:** a custom chart measures the number of cards, estimated time, time logged or average lead time;
  for open cards or cards created or finished in the period; grouped and optionally split by column, status, label,
  assignee, owner, creator, priority, or by day, week or month of creation, finishing, due date or logging. It can be
  drawn as bars, columns, stacked columns, a line, a donut or a table, filtered by column, status, label, assignee and
  priority, with a live preview. A card with several labels or assignees counts once for each, and time per person
  follows **See everyone's time**.

## Collaboration

- **Live updates:** changes made by others appear immediately, and you can see who is viewing or editing a card.
- **Notifications** in the app, by email, as browser notifications, or through Discord, Slack, Microsoft Teams,
  Google Chat, Telegram, LINE, ntfy, Gotify or any webhook. Each person chooses the channels and the events:
  assignments, @mentions, comments, due dates, and moves, status changes, edits, files or archiving of their cards.
  A board can also post its activity to a team channel.
- **Watching:** follow any card you can see, as if you were assigned to it.
- **Reminders:** a "due soon" reminder per card, from 15 minutes to 1 week before the due date (1 day by default),
  and a "starts soon" reminder before the start date, set the same way.
- **Public links:** a read-only link to a board for people without an account. Board managers choose whether visitors
  see comments and may download attachments, and can replace or disable the link at any time.
- **Calendar feed:** a personal feed for Google Calendar, Outlook or Apple Calendar, covering all boards, chosen
  boards or single cards.

## Import and export

- **Export** a board as CSV, as JSON, or as a ZIP archive that includes every attachment.
- **Import** a board from:
  - Trello or Wekan (their JSON export);
  - another Kanb instance (JSON, or a ZIP archive with the files);
  - any CSV file, such as an export from Jira, Asana, GitHub Projects, Excel or Google Sheets. A preview maps its
    columns to card fields.
- People are matched to existing accounts by username or email. Comments keep their original author and date, and
  imported cards do not send notifications. Planka is not supported because it has no board export.

## People and departments

- **Departments** (Admin → Departments): group people into departments. The department appears next to each name,
  and boards can be split into swimlanes by department.
- **The Department page** (in the top bar) manages a department's members, roles, boards and settings:

  | Permission | Allows |
  |---|---|
  | Edit the department | Renaming the department and changing its colour |
  | Manage members | Giving members a role, never one with more permissions than your own |
  | Department boards | Viewing and managing every board created in the department without being a member; recorded in the audit log |

  A built-in **Department admin** role holds every permission and is the only role, besides super administrators,
  that can edit roles. Adding and removing people is reserved for super administrators unless they allow it for a
  department.
- **Profile cards:** hovering over a name or picture shows the person's department and role, their role on the
  current board, their open cards and the boards you share, and their contact details. Only boards and cards you can
  see yourself are counted.
- **Contact details** (Profile → Account): a phone number with country code, up to three other contact methods (for
  example LINE, WhatsApp or DingTalk, or any service you type) and, optionally, your email address. They are shown on
  your profile card to everyone who can sign in. A super administrator can show everyone's email address on profile
  cards (Admin → Security), whatever each person chose.

## Accounts and sign-in

- **Accounts:** administrators create accounts; there is no public sign-up by default. With `ALLOW_SIGNUP=true`,
  people can register themselves, with email confirmation and, optionally, approval by an administrator. Pending
  sign-ups arrive as one combined notification.
- **Board roles:** each board has its own roles (Owner, Admin, Editor, Commenter, Viewer, or custom roles) built from
  a permission matrix. A role can be limited to the cards its members own, and to the columns they may add cards to.
- **Sign-in:** by username or email, with optional two-factor authentication using an authenticator app (or required
  for everyone under Admin → Security), and password reset by email.
- **Single sign-on** with Google, Microsoft (personal or work accounts), Authentik, Keycloak, Authelia or any OpenID
  Connect provider, several at once (Admin → Single sign-on).
  - Existing accounts are matched by verified email address.
  - With `ALLOW_SIGNUP` enabled, new people receive an account under the sign-up rules, optionally only from your
    email domains.
  - Passwords keep working unless single sign-on is required. Super administrators always keep their password, so a
    failing provider cannot lock everyone out.
- **API tokens** (Profile → API) for scripts: read-only or read-write, with an expiry date. The API reference is
  available in the app and in [docs/api.md](https://github.com/Jadepat-C/kanb/blob/master/docs/api.md).
- **Data protection:** every file download is permission-checked by the application, and the file store is never
  exposed to the internet. Stored secrets (SMTP password, webhook tokens, two-factor secrets) are encrypted with a key
  only you hold. See [Security](Security).

## Administration

- **Users** (Admin → Users): create, invite (including several people at once from a pasted list), deactivate and
  delete accounts. Accounts unused for 30, 90 or 180 days can be found and deactivated together.
- **Boards** (Admin → Boards): every board with its owners, size and last activity. Super administrators can change
  any board's settings and members, archive, delete or export it, including boards they are not a member of; such
  changes are recorded in the audit log. Boards without an active owner are flagged and can be given a new one.
- **Activity log** (Admin → Activity): sign-ins and failed sign-ins (with address and device), and account, user,
  board and settings changes, kept for one year. Secrets are never written to it.
- **Sessions:** each person's signed-in devices, with "sign out everywhere", and when they last used Kanb.
- **System** (Admin → System): the running version and whether a newer release exists, database and file sizes, and
  the email status.
- **Announcements:** a site-wide banner, for example for planned maintenance.
- **Security settings** (Admin → Security): require two-factor sign-in for everyone, disable public links for the
  whole site (which stops every existing link at once), and show everyone's email address on profile cards.

## Platform

- **Languages:** English and Thai (with Buddhist-era years); dates are shown as dd/mm/yyyy.
- **Themes:** light and dark.
- **Phones and tablets:** press and hold to drag, or hold and release for the context menu; a full-screen card panel
  and a phone-sized calendar.
- **Installable:** Kanb can be added to a phone's home screen or installed on a desktop like an app.

| | |
|---|---|
| ![Gantt chart with bars, labels and assignees](https://raw.githubusercontent.com/Jadepat-C/kanb/master/docs/screenshots/gantt.png) | ![A card open in dark mode](https://raw.githubusercontent.com/Jadepat-C/kanb/master/docs/screenshots/card-dark.png) |

<p align="center"><img src="https://raw.githubusercontent.com/Jadepat-C/kanb/master/docs/screenshots/phone.png" alt="Kanb on a phone: board and calendar" width="520"></p>
