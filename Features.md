Everything Kanb does, by topic. The [README](https://github.com/Jadepat-C/kanb#readme) has the short version.

**Boards and cards**
- Columns with drag and drop, WIP limits, folding and one-click sorting.
- Cards with a Markdown description that renders as you type, checklists, attachments, comments, labels, assignees,
  colours, 1–3 star priority, start and due dates, and custom statuses (one of which can mean "done").
- Dependencies between cards ("waits for"), with warnings when a card is scheduled before the one it waits for.
- In-app preview for images, PDF, Word, Excel, PowerPoint, Markdown, text, audio and video. Files never leave your server.
- Archive and restore for cards, columns and boards; permanent delete when you mean it. Archived cards open
  read-only, with their history, timesheet and files, for roles with "View the archive" (every role by default).
- Bin columns: in Board settings, pick columns where cards left without activity are archived, or deleted for good,
  after a time you choose (1 day to a year, 30 days by default). The clock starts when a column becomes a bin.
- Swimlanes: split the board into rows by assignee, label, priority, status or department (each person picks their
  own); drag a card to another lane to reassign, relabel or reprioritise it, or add one straight into a lane.
- My day, on the boards page: your overdue cards, what's due today and in the coming days, and what you've started,
  across every board. Tick a card off from there. Choose what it shows in Profile → My day.
- Cards have three tabs under the description: **Activity** (comments and history), **Timesheet** and **Details**
  (colour, when it was created and changed, archive and delete).
- Time tracking on the Timesheet tab: an estimate per card, a timer (one at a time, shown in the header) or time
  entered by hand, every entry in a table with resizable columns, and entries you can fix afterwards. Totals show on
  the card, per person in Analytics and in the CSV export. Roles decide who sees everyone's time, logs time, sets
  estimates and fixes other people's entries.
- Select several cards (Ctrl/⌘- or Shift-click, or *Select* in a card's menu on phones) and move, label, assign,
  date, prioritise, watch or archive them all at once.

**Views**
- Board, calendar (month and week) and Gantt chart for every board, plus a calendar across all your boards. Switch
  views from the dropdown in the board's title bar; the Filters button narrows the cards by assignee ("Assigned to
  me"), label, status, priority and due date.
- Drag cards between days on the calendar, or move and resize bars on the Gantt chart.
- Hover any card for a preview; Ctrl+K searches every board and card you can see.
- Analytics for each board (for roles with "View analytics": Owner and Admin by default): open, finished and overdue
  cards, on-time rate, lead and cycle time (median and 85th percentile), created vs finished per week, cards per column
  over time (cumulative flow), work per column against its WIP limit, stale and blocked cards, each person's workload,
  and breakdowns by label, status and priority, for the last 7 to 365 days.

**Working together**
- Live updates: other people's changes appear immediately, and you can see who is looking at or editing a card.
- Notifications in the app, by email, as browser notifications, or to Discord, Slack, Microsoft Teams, Google Chat,
  Telegram, LINE, ntfy, Gotify or any webhook, chosen by each person. Each person ticks what they want to hear about
  (assignments, @mentions, comments, due dates, and moves, status changes, edits, files or archiving of their cards).
  Boards can also post their activity to a team channel. The bell can clear notifications one by one or all at once.
- Watch any card you can see to hear about it as if it were yours, without being assigned.
- A "due soon" reminder per card: from 15 minutes to a week before the due date, or none (1 day by default), and a
  "starts soon" reminder before its start date, set the same way.
- A read-only public link for a board, for people without an account. The board's managers choose whether visitors
  also see comments and may download attachments, and can replace or turn off the link at any time.
- Board and card templates, and recurring cards (daily, weekly, monthly).
- A personal calendar feed for Google Calendar, Outlook or Apple Calendar: the whole app, chosen boards or single cards.
- Export a board as CSV, JSON, or a ZIP with every attached file.
- Import a board from Trello or Wekan (their JSON export), from another Kanb (JSON, or ZIP with the files), or from any
  CSV (Jira, Asana, GitHub Projects, Excel, Google Sheets…: you match its columns to card fields in a preview). People
  are matched to accounts by username or email; comments keep their original author's name and date, and nobody is
  notified about imported cards. (Planka has no board export, so it isn't supported.)

**Accounts and security**
- No public sign-up by default: admins create accounts. Set `ALLOW_SIGNUP=true` to let people register themselves,
  with email confirmation and, if you want, an admin's approval for each new account (waiting sign-ups arrive as one
  bundled notification).
- Departments (Admin → Departments): put people in a department; it shows next to their name, and boards can be
  split into lanes by department.
- Super admins manage users and every board (Admin → Boards: settings, members, archive, delete, export, even for
  boards they aren't on; such changes go to the audit log); each board has its own roles (Owner, Admin, Editor, Commenter, Viewer, or your own)
  built from a permission matrix. A role can be limited to the cards its members created, and to the columns they
  may add cards to (pick one column to send every new card there).
- Sign in with username or email, two-factor sign-in with an authenticator app (optional, or required for everyone
  under Admin → Security), password reset by email.
- Single sign-on with Google, Microsoft (personal or work accounts), Authentik, Keycloak, Authelia or any OpenID
  Connect provider, several side by side (Admin → Single sign-on; a button for each on the sign-in page). Existing accounts are matched by verified email address; with `ALLOW_SIGNUP` on, new people
  get an account under the sign-up rules (optionally only from your email domains). Passwords keep working unless
  you require single sign-on, and super admins always keep theirs, so a broken provider can't lock you out.
- Personal API tokens (Profile → API) for scripts, read-only or read-write, with an expiry; the API reference is in
  the app (Profile → API → API reference) and in [docs/api.md](https://github.com/Jadepat-C/kanb/blob/master/docs/api.md).
- Every file download is permission-checked by the app; the file store is never exposed to the internet.
- Stored secrets (SMTP password, webhook tokens, 2FA secrets) are encrypted with a key only you hold.

**For admins**
- Activity log: sign-ins and failed sign-ins (with address and device), account, user and settings changes, kept for
  a year. Secrets are never written to it.
- Each person's signed-in devices with "sign out everywhere", and when they last used Kanb. Find accounts that
  haven't been used for 30/90/180 days and deactivate them in one go.
- Every board in one list, with its owners, size and last activity; boards left without an active owner are flagged
  and can be given a new one.
- System page: version and whether a newer release exists, database and file sizes, and whether email is working.
- A site-wide announcement banner (e.g. planned maintenance), and inviting several people at once from a pasted list.
- Public board links can be turned off for the whole site (Admin → Security), which stops every existing link at once.

**Everywhere**
- English and ไทย (with Buddhist-era years), light and dark themes, dates as dd/mm/yyyy.
- Works on phones and tablets: press and hold to drag, hold and let go for the right-click menu, full-screen card
  panel, phone-sized calendar.
- Can be installed to a phone's home screen or desktop like an app.

| | |
|---|---|
| ![Gantt chart with bars, labels and assignees](https://raw.githubusercontent.com/Jadepat-C/kanb/master/docs/screenshots/gantt.png) | ![A card open in dark mode](https://raw.githubusercontent.com/Jadepat-C/kanb/master/docs/screenshots/card-dark.png) |

<p align="center"><img src="https://raw.githubusercontent.com/Jadepat-C/kanb/master/docs/screenshots/phone.png" alt="Kanb on a phone: board and calendar" width="520"></p>
