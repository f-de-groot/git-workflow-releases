<img src="https://raw.githubusercontent.com/f-de-groot/git-workflow-releases/main/logo.png" width="72" alt="GitWorkflow">

# GitWorkflow - user manual

A desktop Git client with built-in terminals: the commit graph, everything git does every day,
a working directory per branch, and terminals that can run Claude Code next to the code they
are about to change.

This page describes the version currently on the
[releases page](https://github.com/f-de-groot/git-workflow-releases/releases/latest). It is
published again with every release, so what you read here is what you can download.

GitWorkflow is an internal tool, provided as is. It drives git, and git commands can destroy
work, so keep backups. Found a bug, or missing something? Tell Franklin - the source repository
is private, so there is no issue tracker you can reach.

---

## Install

1. Open the [latest release](https://github.com/f-de-groot/git-workflow-releases/releases/latest)
   and take `GitWorkflow_x.y.z_x64-setup.exe` from **Assets**.
2. Run it. Windows SmartScreen warns because the installer is not signed yet: choose
   **More info -> Run anyway**.
3. It installs per user, so no administrator rights are needed.

The `.msi` next to it is the same app for managed deployment (Intune/GPO); `latest.json` is for
the updater and not something you download by hand.

> On a machine with **Smart App Control** switched on, Windows blocks unsigned installers
> outright instead of warning. Until signing is in place, GitWorkflow cannot be installed there.

## Updates

GitWorkflow checks for a new version on startup and installs it itself; every update is signed
and verified before it is applied. You can also check from **Settings -> About -> Check for
updates**, and switch the startup check off in the same place. The update dialog lists what
changed in the new version; the releases page has the same notes, with those of earlier versions
below them. There is no need to come back to the releases page after the first install.

## What you need on your machine

| | |
|---|---|
| **git** | **Required.** GitWorkflow ships no git of its own: every action runs the `git` on your `PATH`. Install with `winget install Git.Git`, then check with `git --version` in a fresh terminal. Without it the app starts but every action fails with *"git was not found on PATH"*. |
| **Claude Code** | Optional, for the Claude buttons and the Claude sessions. It is the `claude` CLI, not the desktop app, installed globally and signed in once on this machine, with a subscription or API credit. **Settings -> Claude** has an **Install Claude Code** button and an **Is Claude installed?** check that tells you which of those four is missing. No Claude? Switch **Use Claude** off and every Claude entry point disappears; the rest of the app is untouched. |
| **GitHub CLI (`gh`)** | Optional. Only used as a fallback for listing pull requests when you have not signed in to a hosting account. |

> A desktop app inherits the `PATH` from the moment it started. Install something while
> GitWorkflow is open and you may have to restart it before the app sees it.

## Sign in

**Settings -> Workspace** holds your identities. A **workspace** is a named identity with its own
hosting accounts, so a work account and a private account can live side by side; switch
workspaces and the next clone, fetch, pull or push authenticates as that account.

Per workspace you can connect **GitHub** and **Bitbucket**, both through **Sign in with …**,
which opens your browser. You sign in at the provider itself, including your organisation's
SSO/2FA; GitWorkflow never sees your password, and tokens are stored in Windows Credential
Manager. Bitbucket tokens expire after two hours and are refreshed automatically.

Signing in gets you:

- **push and pull over HTTPS without an SSH key** - no more credential popups for these hosts;
- **Browse GitHub… / Browse Bitbucket…** in the clone dialog, a searchable list of your repositories;
- pull requests **inside the app**: the list, the diff, creating one, and merging it;
- creating a new repository at the host from **Repos -> Create repository**.

Bitbucket team workspaces cannot be listed by an app any more, so fill in their slugs
(comma separated, the part after `bitbucket.org/`) in the same panel.

SSH remotes keep working through your own `~/.ssh/config` and agent. You can pick a specific key
per workspace and provider, and it is used only where HTTPS is not an option. A remote can be
switched over with **right-click the remote -> Switch to HTTPS**.

Bitbucket no longer takes SSH on `bitbucket.org`; it moved to `ssh.bitbucket.org`. A remote that
still points at the old host fails on every fetch and push, so right-clicking it offers
**Switch URL to ssh.bitbucket.org** (your key keeps working there), and the error after a failed
push offers the same switch.

## The window

Every button has one place, decided by what it works on:

- **Top row - the repository and the app:** the **repository tabs** on the left - every open repo
  is a tab with the project's favicon (or the app icon when it has none) and its name, plus the
  number of commits a push would send on the open one, and they are remembered between sessions. On the right **Repos**, then
  **Worktree** inside a worktree, and then **Pull requests** (once you have signed in to GitHub or
  Bitbucket), **Jobs** (with the number that need you or are running), **PR review**, the keyboard button (**F1**, the shortcuts) and **Settings** (click it
  again, or the close button in Settings, to close it). With repo tabs switched off, the
  repo and current branch are shown instead.
- **Second row - the views:** **Git** (Ctrl+1), **Claude** (Ctrl+2), **Explorer** (Ctrl+3),
  **Terminal** (Ctrl+4), **Issues** (Ctrl+5) and **Worktrees** (Ctrl+6) on the left, and on the
  right **the buttons of the view you are in** - always in the same spot, with the view's **+**
  button (**New issue**, **New worktree**) last and, for a website,
  **Preview** (the local site of the repository or worktree on screen) on the far right in
  every view; its tooltip says whether the local web server serves it. Every view has a colour
  of its own: the view you are in is filled in it, and its session or file tabs take the same
  colour. In the Claude view the order is **Tasks** (a chat) or **Prompt history** (Claude
  Terminal), **Skills**, **Checklist**, **Preview**. In the Claude and Terminal views a new session is the **+** right
  after the last session tab. In a narrow window the
  other views show only their icon. Views you never use can be switched off in
  **Settings -> General**.
- **Git view buttons:** search (the magnifier, or **Ctrl+F**), **Refresh**, **Fetch**, **Pull**,
  **Push**, **Undo**, and **Pop stash** when there is a stash. Refresh and Undo are icons;
  rest the pointer on one for its name, and on Undo for what it would take back. When an
  automatic fetch fails, the Fetch button shows a warning sign, with the error in its tooltip.
  The arrow next to Pull and Push picks
  what a click on the button does (for Push: push, push and set upstream, or force push with
  lease), and the choice is remembered. With Pull set to fetch, the separate Fetch button goes
  away. **Pull** shows how many commits it would bring in and **Push** how many it would send,
  and so does the repo tab next to the branch name (as of the last fetch); a button with
  something to do is tinted blue. A force push always asks first, and the button then
  reads **Force push** in red. While
  the graph is filtered, a yellow **Only 'X'** or **N branches hidden** button in front of them
  shows everything again.
- **Sidebar** (Git view): local and remote branches, pull requests, tags and stashes.
- **Progress** shows on the button you pressed: Fetch, Pull, Push, Undo, Pop stash, Commit
  and Commit and push turn their icon into a spinner while they run.
- **Status bar** at the bottom: what the app is doing right now (fetching, pulling, refreshing,
  with a green check when it is done), and on the right the Claude model and your plan usage
  (see *Terminals and Claude*).

### A view in a separate window

The **Git**, **Explorer**, **Issues**, **Worktrees**, **Claude** and **Terminal** views can each be
opened in a window of their own, per repository: the window button at the far right of the view bar opens the view of
the repository on screen beside the main window. The Explorer of one repository and the Explorer
of another can each have their own window; asking for one that is already open brings it to the
front.

- The window shows that one view of that one repository, with the view's own buttons at the top
  and **Dock back** at the far right. Closing the window does the same: the view goes back into
  the main window, and nothing is lost.
- In the main window that view shows **is open in a separate window**, with **Show window** and
  **Dock back**.
- **Switching repository tabs** brings that repository's separate windows to the front (a
  minimized one is restored), so the window you see is always the one of the tab you picked. The
  main window keeps the keyboard.
- An action that belongs to another view goes to the window that has it: **Show in Explorer**
  from the Git view opens the file in the separate Explorer window, a worktree opened from a
  separate Worktrees window opens as a repository tab in the main window.
- The Explorer saves its open files before it moves, and opens them again in the new window.
- **Claude and Terminal sessions move along without stopping:** a shell or Claude Terminal keeps
  its screen and scrollback, a chat keeps its Claude process, even in the middle of an answer.
  Docking back, closing the window or closing the repository hands them back the same way. The
  questions before closing the app, installing an update or removing a worktree count the
  sessions in every window.
- **Closing a repository tab** closes its separate windows as well, and **closing the app**
  closes them all. A file that could not be saved is asked about first; keep it and the window,
  and the tab or the app, stays open.
- Settings, the theme and the hosting accounts are the same in every window.

Diffs and opened files appear as a page over the graph with a close button at the top right. A
menu closes when you click anywhere outside it or press **Esc**, and the arrow keys move through
it. Right-clicking only ever opens the app's own menus - never the browser menu with *Reload*,
which would end every running session.

**Dialogs** all work the same way: **Esc** or a click beside the dialog cancels it, the main
action is the blue button on the right, and a dialog in which you typed something asks before it
throws that away. While a dialog is busy (saving, for instance) it stays open until it is done;
the clone dialog is the exception, see below.
Messages appear at the top right, below any open dialog; after deleting a branch or a stash the
message has an **Undo** button.

## Open, clone or create a repository

**Repos** has four entries: **Clone repository**, **Open repository or folder** (a repository,
or any project folder), **Create repository** (a new repository at GitHub or Bitbucket, with a
**Clone now** button afterwards) and **Initialise a folder** (`git init` on a folder you already
have). With no repository open, the Git view offers **Open repository or folder** and **Clone
repository** as well.

A folder that is not a Git repository opens as a tab like any other. Claude, the Explorer (search,
Go to file and Go to symbol included) and the Terminal work on it as it is; Git, Issues and
Worktrees are greyed out in the view bar, and File history and Blame are left out of the Explorer.
**Initialise Git** at the top of the window (also in the command palette) makes the folder a
repository - `git init`, a `main` branch and an empty initial commit - in the same tab, with its
terminals, Claude sessions and open files kept. A `git init` in the folder's own terminal is
picked up too.

Cloning shows git's own progress and opens the clone when it is done. A large repository can take
a while: **Run in background** (or **Esc**) closes the dialog and lets the clone carry on, with its
progress in the status bar at the bottom. When it is done, the repository appears as a new tab -
or opens straight away if no repository was open. Keep the app open until then; closing it stops
the clone. **Cancel** stops the clone instead and deletes the folder it was filling. Prefer the HTTPS URL: then the account you signed in with does the authenticating.

## The commit graph

Five columns: **branch and tag labels** (tinted in the lane colour of their branch, local and
remote merged into one label with a monitor and a cloud icon), the **graph** itself, the
**message**, the **commit** hash and the **date**. The date is as short as its age allows: the
time for today, weekday and time for this week, day and month for this year, with the full date
and time in its tooltip. Drag the separators to resize; the widths are remembered and grow with
the graph font size. A commit with several branches or tags lists them all, one under the other, and its
row grows to fit them.

- **Click a commit** to open its files and diff over the graph. **All files** shows the whole
  commit; click one file for just that file. **Side by side / Unified** is a switch at the top
  right, and side by side highlights the changed words within a line. A very large diff (over
  5,000 lines or 1 MB) waits for **Show anyway** before it is drawn.
- **Ctrl-click / Shift-click** selects several commits: you get one list of every file they
  touch, with **×2**, **×3** behind a file more than one of them changed.
- **Click a branch label** for a detail panel with that commit and its files; **double-click** it
  to check the branch out (uncommitted work is stashed first, and a **Pop stash** button appears
  among the Git buttons to put it back).
- **Search** (or **Ctrl+F**) filters the graph live on message, author, email, hash or stash,
  with **Enter / Shift+Enter** to jump between matches and **Esc** to clear it.
- The repo is watched for changes, so commits, checkouts and edits from a terminal show up by
  themselves within about half a second. **Refresh** is still there.

## Committing

Uncommitted work appears as a row **Uncommitted changes (N)** above the graph, and its panel opens
on the right by itself whenever nothing else is shown there - so the commit box is simply there
while you work. Clicking a commit shows that commit instead; closing it brings the changes back.
Close the changes panel and it stays closed until the working tree is clean again or you click
the row. In the panel:

- Left: **Staged** and **Changes**, with each file's state as a letter: **M** modified, **A**
  added, **D** deleted, **R** renamed, a green **+** for a new file Git does not track yet and a
  red **U** for a conflict. Hover a
  file for its stage or unstage button, or use **Stage all** / **Unstage all**. Right-click a file
  for **Stash this file**, **Show in Explorer view** (which opens it in the Explorer view at its
  first change) or **Discard changes**.
- **Per hunk:** click a file and use **Stage hunk** on a hunk header in the diff. That is how you
  split one file over two commits.
- **Stash all** at the top puts everything aside in one stash, untracked files included.
- Type a **Summary** and press **Commit** (or **Commit and push**). The counter next to it
  (`12/72`) turns yellow past 72 characters, because the first line is what every log and graph
  shows. Tick **Description** for a body under it.
- **Write message with Claude** writes the message from the staged diff, in English, in the style
  of your recent commits. Which model writes it is set under **Settings -> Claude -> Commit message
  model**.

## Branches, merging and rebasing

Right-click a branch - in the sidebar or on its label in the graph, it is the same menu - for
pull, push, **Create pull request**, check out, **Edit commit message**, **Revert commit**, then
everything about the branch itself together: **Create branch here**, **Rename branch**, **Copy
branch name**, and hide, solo or pin it in the graph. Below that **Create tag here** and **Create
worktree from this commit** and, always in the last group, **Reset to this commit** and the
deletes (also several branches at once after Ctrl-clicking them).

The menu of a local branch has every choice of the toolbar's Pull button - **Fetch all**, **Pull**
(fast-forward if possible, fast-forward only, or rebase) - plus **Push** and **Push (force with
lease)**, so you can force push a branch without checking it out. It always asks first. A branch
that is not checked out can only be pulled by fast-forward; **Pull (rebase)** is greyed out until
you check it out.

Right-click a tag - in the sidebar or on its label in the graph - for the same kind of menu, in
the same order: **Push tag**, the actions on its commit, **Create branch here**, **Create tag
here** and **Copy tag name**, and last **Reset to this commit**, **Delete tag** and
**Delete tag on** the remote. A right-click anywhere else on a commit row opens the commit's own
menu, with the same groups in the same order.

**Merging and rebasing is drag and drop:** drag a branch onto another branch and pick **Merge**,
**Rebase**, **Interactive rebase** or **Reset** from the menu that always appears. Dragging a
commit onto a branch offers **Cherry-pick** or **Reset**. Every confirmation names what it acts on
and says whether **Undo** can take it back; a merge warns you when it is going to conflict.

**Interactive rebase** opens a window with the newest commit on top: choose **Pick**, **Reword**,
**Squash** or **Drop** per commit (or press **P / R / S / D**), reorder with the up and down
arrows, then **Start rebase**.

## Conflicts

A merge, rebase, pull or cherry-pick that conflicts puts a **yellow bar** above the views with
the conflicting files. Click one and the **conflict editor** opens: tick **per line** which side
to keep, use **Use current / Use incoming / Use both**, edit the output at the bottom freely, and
**Save and stage** writes it.

With Claude available there is also **Resolve with Claude** for one file, **Resolve all with
Claude** for every conflicting file at once, and **Finish rebase with Claude**, which keeps
resolving and continuing until the whole rebase is done. Those runs happen in a panel at the
bottom right, so you can carry on working; **Stop** there ends a run at once and leaves the file
it was on untouched. If Claude cannot resolve a file the whole rebase is aborted and your branch
is exactly where it was. Claude reads the whole file but only writes the conflicting parts, so
the rest of the file stays exactly as it was. Which model and effort Claude uses is set under
**Settings -> Claude -> Conflict resolution**; by default it follows your own Claude Code
settings.

Or resolve them in the terminal, or press **Abort merge / Abort rebase** in the bar. Abort and
**Skip commit** ask first: both throw work away.

## Undo

**Undo** among the Git buttons reverses the last thing the app did in this repository: a commit
(`reset --soft`, so the files come back staged), a merge or rebase, creating or deleting a
branch, or deleting a stash. The arrow next to it shows the last ten; you undo one step at a time.
Has the repository moved on since, or is another branch checked out, the undo refuses, says why
and changes nothing. The list is not
persisted: it starts empty when the app starts.

## Worktrees

A **worktree** is a second working directory of the same repository with its own checked-out
branch - its own files, its own terminals and its own Claude session. Working on three branches
at once without stashing or switching is the point of the whole app.

- **Worktrees** (Ctrl+6) lists them. **New worktree** takes an existing branch name or a new
  one; with a default folder set in **Settings -> Repository** it is created without further
  questions. Click a row to switch to it.
- New worktrees can copy the things git does not track but your app needs to run -
  `vendor`, `public/build`, `.env` - from the worktree you came from; the list is in
  **Settings -> Repository -> Copy into a new worktree**.
- **Preview** in the view bar opens the local site of the worktree you are in, at the address
  your local site server actually serves it on. Optionally the app can create and remove that site
  per worktree (**Settings -> Repository -> Local site server**).
- **Worktree** in the top row, while you are in a worktree, holds the two ways to end it:
  - **Finish worktree** is how work leaves a worktree: commit, push, then either open a
    **pull request** or **merge locally**, then clean up the worktree and (optionally) the branch.
    It stops at the first thing that fails, with nothing removed yet.
  - **Remove worktree** only removes the working directory and keeps the branch and its commits.

New worktrees are created from the repository itself, never from inside another worktree, and a
branch can only be checked out in one worktree at a time.

## The Explorer

**Explorer** (Ctrl+3) is the file tree on the left and the files you opened on the right, as tabs.

- **Click a file** to open it; several files stay open at once, each with its own scroll position
  and undo history. **Ctrl+W** (or **Ctrl+F4**) closes the one on screen, **Ctrl+Tab** or
  **Alt+Right** walks to the next and **Ctrl+Shift+Tab** or **Alt+Left** to the previous one.
  **Ctrl+E** lists the open files, the one you looked at last first: **Enter** takes you back to
  the file you were just in, typing filters the list.
- **Files are editable right away** and **save themselves**: 5 seconds after you stop typing, and
  immediately when you leave the tab or the view, when the window loses focus, when the tab closes
  and before any git command that reads your files. **Ctrl+S** writes now. The badge next to the
  file name says where it stands - **Unsaved changes**, **Saving…**, **Saved**.
- A file that changed on disk while you were editing it is never overwritten: a bar appears with
  **Reload from disk** and **Overwrite**, which asks first.
- **Markdown files** (`.md`) open **rendered**: headings, lists, tables, task lists, links and
  coloured code blocks, in the app's theme. **Preview** / **Code** next to the file name (or
  **Ctrl+Shift+V**) switches to the text to edit it; the preview shows what you typed, saved or
  not. A web link opens in the browser, a link to another file in the repository opens it as a
  tab, and an image that cannot be shown here (a path inside the repository, for one) shows its
  alt text instead.
- **Ctrl+click a name** - a function, method, class, constant, enum case or variable - and a
  popup lists where it is **defined** and, below that, **every file it is used in**, with the
  matching lines. The definition is selected, so **Enter** goes there; **Up** and **Down** walk the
  usages, and typing filters the list by path. The line you clicked is marked **clicked**. The
  usages are every place the exact name is written as a word, in any type of file; ignored
  files and vendor folders are left out.
- **Ctrl+click an import** (a path in quotes) opens that file. **Ctrl+B** on a name jumps straight
  to its definition, without the list. Hold **Ctrl** over the code and the name or import under the
  pointer is underlined: that is what a click opens. **Ctrl+Alt+B** on an interface or class lists
  where it is implemented or extended (`implements`, `extends`, Rust's `impl ... for`); on a method
  name with no such answer, every declaration of that name.
- **Find your way in a file.** Put the caret on a name and every other place it appears in the file
  is marked; a selection on one line marks the other places that text appears. Stripes beside the
  scrollbar show where they are, along with the matches of **Ctrl+F** and the problems the
  language server reports. The column beside the code lists the symbols in the file and filters as
  you type; **Ctrl+F12** opens the same list as a popup to type in (`gtu` finds `getUser`), with the
  one the caret is in selected. **Alt+Up** and **Alt+Down** go to the previous or next function,
  method or class.
- **Back and forward.** Every jump - to a definition, a search hit, a line, another file - is
  remembered. **Ctrl+Alt+Left** (or the mouse's back button) goes back to where you were,
  **Ctrl+Alt+Right** (or the forward button) forward again. **Ctrl+Shift+Backspace** goes to the
  place you last edited; press it again for the one before. **Ctrl+Shift+E** lists these recent
  locations with the line that is there, the ones you edited marked **edited**.
- **Ctrl+G** goes to a line: type `42`, or `42:7` for a column as well, and press **Enter**.
- **Ctrl+F** finds text in the open file. Every match is marked, the current one stronger;
  **Enter** or **F3** goes to the next one, **Shift+Enter** or **Shift+F3** to the previous one,
  the three buttons (or **Alt+C**, **Alt+W**, **Alt+R**) match case, find whole words only, or read
  the query as a regular expression (`$1` in the replacement is its first group), and **Esc**
  closes the bar with the match still selected. Text you selected
  on one line becomes the search. **Ctrl+R** opens the same bar with a replace row: **Replace**
  (or **Enter** in that box) replaces the current match and moves on, **Replace all** does every
  match at once. Both are one **Ctrl+Z** away.
- **Line editing:** **Ctrl+/** comments the selected lines out, or back in when they all are
  comments already (`//`, `#`, `--` or `<!-- -->`, depending on the file type). **Ctrl+D**
  duplicates the line, or the selection when there is one. **Alt+Shift+Up/Down** moves the
  selected lines up or down.
- **More carets and blocks:** **Alt+Shift+click** adds a caret, so you can type in several places
  at once; **Alt+drag** selects a column. **Esc** goes back to one caret. **Enter** indents the
  new line the way the language expects, **Tab** and **Shift+Tab** indent and unindent the
  selected lines, and the bracket that belongs to the one at the caret is marked.
- **Completion, usages and problems.** PHP, TypeScript and JavaScript (with JSX), CSS, SCSS,
  Less, HTML and JSON files get a language server: Intelephense for PHP, the TypeScript
  language server for TypeScript and JavaScript, and one package for CSS, HTML and JSON.
  The first time, the bottom right of the editor offers **Install**: that downloads it from npm
  into the app's own data folder (Node.js has to be installed). The TypeScript server always
  runs that TypeScript, never a copy a project brings along in its `node_modules`, so opening a
  file in a cloned repository never runs code from it. After that it starts by itself
  for every repository, reads the project once (the status says so while it does), and then:
  - suggestions appear while you type (**Ctrl+Space** asks for them); **Enter** or **Tab** takes
    one, **Esc** closes the list;
  - hovering over a class, function or variable shows its signature and doc comment, and the
    parameters of a call show while you type them;
  - **Ctrl+click** and **Ctrl+B** find the definition through the language server, into
    `vendor/` and `node_modules/` too; when it has no answer, the app's own search takes over as
    before;
  - **Alt+F7** (or **Shift+F12**) finds the usages of what the caret is on: one goes there
    directly, more open a list;
  - errors and warnings get a wavy line; hover over it for the message. For PHP these are
    syntax errors; TypeScript also gets type errors, CSS unknown properties;
  - **Shift+F6** renames what the caret is on - a variable, function, method, class or CSS
    class - in every file that uses it. Type the new name and press **Enter**. When other files
    change as well, the app first says how many; files that are not open are written to disk
    straight away, and **Ctrl+Z** undoes the change only in files that are open. For PHP the
    rename is built from the usages Intelephense finds (its own rename needs a paid licence):
    `$total` stays a variable when you type `sum`, and `\App\Foo` becomes `\App\Bar`. A class
    keeps its file name;
  - **Ctrl+Alt+L** (or **Shift+Alt+F**) reformats the file, or only the selection when there is
    one. JSON, CSS, HTML, TypeScript and PHP can be formatted;
  - **Alt+Enter** opens the quick fixes and refactorings for the caret or the selection - in
    TypeScript and JavaScript, for one, adding a missing import or extracting a function. PHP
    has none without a paid Intelephense licence.
  If the server stops, the status says why and offers **Retry**.
- **Folding:** the arrows beside the line numbers fold a function, class or block away;
  **Ctrl+Shift+[** folds the block the caret is in and **Ctrl+Shift+]** unfolds it.
- Every tab keeps its own undo history (**Ctrl+Z**, **Ctrl+Y** or **Ctrl+Shift+Z**) for as long as
  it is open.
- **The tree shows what git sees:** a changed file's name takes the colour of its status in the Git
  view (modified, added, renamed, conflicted; a new file counts as added), and so does its tab. A
  folder with a change somewhere inside it is coloured as modified, so you can follow the colour
  down to the file. **Alt+F1** unfolds the tree to the file on screen and selects it; the pin
  above the tree does that for every file you open.
- **Right-click a file or folder** for new file, new folder, cut, copy, paste, duplicate, rename,
  copy path, **Find in folder**, **Show in File Explorer**, file history or blame, and last **Delete** (to the Recycle
  Bin, so it can be restored). **New file** and **New folder** on a file create it in the folder
  that file sits in; right-click the empty space below the rows for the repository root.
  **Drag a row onto a folder** to move it, or hold **Ctrl** while dropping to copy it. The buttons
  above the tree make a new file or folder and show or hide the folders git ignores.
- **Copy, cut and paste in the tree** work as in Windows Explorer. Click a row and press
  **Ctrl+C** (copy) or **Ctrl+X** (cut; the row dims until it is pasted), click the folder it
  should go to and press **Ctrl+V**. Pasted back into the folder it came from, a copy is named
  with `-copy` before the extension: `index.php` becomes `index-copy.php`, then
  `index-copy-2.php`, and `.env` becomes `.env-copy`. Folders are copied with everything in them.
  **Ctrl+D** duplicates a row in place, **F2** renames it and **Delete** deletes it.
  What you copy or cut in the tree can also be pasted in Windows Explorer (a cut is then moved
  out of the repository), and pasted into a text field it is the file's path.
- **Paste from Windows Explorer:** copy files or folders in Windows Explorer (or anywhere else:
  a mail, a screenshot), click the folder in the tree you want them in, and press **Ctrl+V** (or
  right-click and **Paste**). They are copied
  into that folder - a file you click hands it to the folder it sits in, the empty space below the
  rows is the repository root, and an existing file is never overwritten (the copy gets a `-copy`
  name instead). Folders come with everything in them, without a size limit. Files that were cut
  in Windows Explorer are copied as well; the originals stay where they were. That still holds
  once the clicked file is open in the editor: a copied file goes to the tree, copied text stays a
  paste into the file. A path on the clipboard works just as well (**Copy as path** in Windows
  Explorer, or this tree's own **Copy absolute path**).
- **Drag files in from Windows Explorer** onto a folder in the tree (or onto the empty space
  below the rows for the root) to copy them there, up to 20 MB each. A dragged folder arrives
  without its contents, so the app says so instead: copy a folder and paste it with **Ctrl+V**.
- **Press the left Shift twice** (or **Ctrl+Shift+N**) for **Go to file**: type part of a file
  name and pick it from the files of the project. A slash in what you type matches the folder as
  well (`models/user`), and `UserController:42` opens the file at line 42. Tick **Include ignored
  files** (or press the left Shift twice again) to search what git ignores and the dependency
  folders such as `vendor/` and `node_modules/` as well; they are listed after the project's own
  files. The box starts unticked every time, and while it is, the popup says how many matches it
  left out.
- The same popup has two more tabs (**Tab** walks them): **Classes** (**Ctrl+N**) finds a class,
  interface, trait or enum by name, **Symbols** (**Ctrl+Alt+Shift+N**) a function, method, constant,
  enum case or variable. The match is loose and capitals count as initials: `UC` finds
  `UserController`. The app's own search covers the project's files in every language; when a
  language server runs for the repository, what it knows is added, dependencies included (marked
  **dependency**). **Enter** opens the file at the declaration.
- **Press the right Shift twice** (or **Ctrl+Shift+F**, or the magnifier above the tree) for
  **Search in files**: a popup that searches file names and the contents of every file, in one
  list. **Up** and **Down** walk the results and **Enter** opens one at its line. **Select text in
  a file first** and **Ctrl+Shift+F** searches for that text straight away. The buttons beside
  the box (or **Alt+C**, **Alt+W**, **Alt+R**) match case, find whole words only, or treat the
  query as a regular expression. The lines come in their syntax colours, and below the list a
  preview shows the lines around the selected hit. The popup remembers the last search. Ignored
  files and vendor folders are left out here.
  - **File mask:** type globs in the mask field, separated by commas - `*.php, *.ts` - and a leading
    `!` leaves files out (`!*.test.ts`).
  - **Find in folder** on the right-click menu of the tree searches only that folder (for a file,
    the folder it is in), even when it is `vendor/` or ignored. The popup shows **in** *folder*;
    its **x** searches the whole project again.
  - **Replace in files:** **Ctrl+Shift+R** (or the replace button in the popup) shows a second row.
    **Replace all** (or **Enter** in that box) first says how many matches in how many files will
    change. Files open in a tab change in their editor, so **Ctrl+Z** there takes it back; files that
    are not open are written to disk straight away. With **Regex** on, `$1` in the replacement is
    the first group.

## Issues and pull requests

**Issues** (Ctrl+5) shows the issues of the repository as a **List** with a detail panel, or as a
**Board** of the GitHub project whose cards you drag between statuses. **New issue** (or the
**+** on a board column, which sets that status) opens a dialog with title, description,
assignee, labels, type and status; nothing is written until you press **Create issue**. A new
issue starts assigned to you (when you can be assigned in that repository) and without labels.
The detail panel shows the description and the comments formatted the way GitHub does, including
screenshots and other images uploaded to the issue.

Two buttons hand an issue to Claude: **Pick up with Claude** types it into a session, and
**Create worktree and pick up with Claude** makes the worktree for it first. **Close issue** in
the detail panel closes it on GitHub as completed, not planned or a duplicate, after asking.

**Pull requests** in the sidebar lists the open ones. Click a PR to see the full diff in the app,
with **Open in browser** and **Merge** (merge commit, squash and merge, or rebase and merge, with
a confirmation). After a merge the app fetches right away, so the merge commit shows up in the
graph without a Fetch by hand.

**Right-click a branch -> Create pull request** opens the create dialog: source and target
repository (so a fork works too), the branches, a title and a description, or **Write title and
description with Claude** to have Claude write them from the commits and the diff. Afterwards
you get the URL of the new pull request.

To have a PR reviewed: the **Review with Claude** button on its row in the sidebar, or on the
pull request itself, types the review instruction into a Claude session. **PR review** in the top
row opens a session of its own for any pull request URL you paste into it. When a review in such a
tab finishes while you are elsewhere, you get a notification and the Claude mark on the tab beats
until you open it.

### The pull request overview

**Pull requests** in the top row opens a page, like Settings, that lists the open pull requests
of all your accounts together (click the button again or the ✕ to close it): on
GitHub those of your organisations and your own repositories, on Bitbucket those of the
workspaces set in Settings -> Workspace. Only pull requests that still wait for a reviewer are
listed: a colleague's pull request that is already **Approved** or **In review** is left out.
Yours are always listed, whatever their state. The number on the button is the new pull requests
of colleagues you have not approved yet. Four tabs:

- **New** - everything opened in the last 7 days (the number is a setting), yours included and
  marked **Yours**; drafts of colleagues are left out.
- **Mine** - your own open pull requests, drafts included, so you see what is still waiting.
- **This repo** - the pull requests of the repository open in the app (matched on its
  GitHub or Bitbucket remotes).
- **All** - everything in the list, grouped per repository.

**Last [N] days** sets how old a pull request may be to be listed: 30 days by default, anything
from 1 to 365. Lowering it shortens the list at once; raising it fetches again. The search field
filters on repository name, and the menu next to it sorts by date: **Newest first**, **Oldest
first** or **Recently updated**.

Each row shows the repository, number, author, age and branches, and where the pull request
stands: **Not reviewed**, **In review**, **Changes requested** or **Approved**, plus **Approved by
you** when you approved it yourself. Click the title to open it in the browser. The list is laid
out in columns, so every status and button sits under the one above it; hover over any of them
for a tooltip. The action columns act on the pull request directly:

- **PR review** opens a PR review tab that reviews this pull request right away with the
  `pr-review` skill.
- **✓** approves it. Greyed out for your own pull requests and once you have approved it; the
  tooltip says why.
- **✕** closes it without merging, after asking. On Bitbucket that is a decline, which cannot be
  undone; on GitHub it can be reopened.
- The arrow opens it in the browser.

With the background check on, the app looks every 5 minutes and sends a Windows notification for
new pull requests and for a colleague approving one of yours. Clicking it opens the overview on
the right tab. Both are set in **Settings -> Workspace -> Pull requests**.

## Terminals and Claude

- **Terminal** (with a +) opens a shell (PowerShell on Windows), **Claude** (with a +) opens one
  that starts `claude` straight away. Both open in the repository you have open. The button is the
  last one on the right of the view row; the sessions are tabs in the row under it, and the close
  button on a tab ends that session.
- Terminals keep running in the background - on another repo tab, in another view. Only closing
  the tab itself ends a session.
- **Name a Claude session:** a new one is called after the repository and a number
  (`git-workflow #1`). **Right-click its tab** (or press the menu key on it) and type a name to tell
  your sessions apart; leave the field empty to go back to the number. In a chat the session takes
  the same name (as **/rename** does), so **/resume** lists it under that name; in Claude Terminal
  only the tab changes. Typing **/rename a name** in a chat renames the tab as well, and a
  conversation you pick up with **/resume** brings its name to the tab.
- **A Claude session opens in Claude Terminal**, Claude Code's own interface. The **GitWorkflow
  Chat** button in the view row continues the same conversation as a chat the app draws: your prompts,
  Claude's answers and the files it changed. The **Claude Terminal** button brings it back, and the
  chat picks up again with the earlier turns read back and a **Continued here** line. To open new
  sessions as a chat, set **Settings → Claude → Open as** to **GitWorkflow Chat**.
- **How much of Claude's work you see** in a chat: **Everything** (every step), **Condensed** (the steps
  fold into lines such as "Read 3 files, ran 2 commands" that open to them, while everything Claude
  writes stays in sight) or **Answers only** (the answers, including what Claude replied to a
  prompt you sent while it worked). Set the default in **Settings → Claude → Chat shows**, or switch it for
  one chat in the view row. Under every answer that changed files there is a **Changed N files**
  card: click a file to see its diff, or open it in the Explorer. Changes Claude made through a
  shell command (rather than its edit tools) are not in that card.
- **Every prompt in a chat is a task.** **Enter** adds it to the queue of that chat, and Claude
  takes the tasks one after the other: the next starts by itself once Claude is done. **Alt+Enter**
  adds the prompt to the task Claude is working on instead: Claude takes it in at its next step and
  answers it in the same reply, where it shows as *Added while Claude worked*. When Claude has
  answered but still runs something in the background (a dev server, a watcher), **Enter** does the
  same: the input then says *Reply to Claude*, and your reply goes into that task at once instead of
  waiting behind it. Pick a branch under the input to make it a new task anyway. **Shift+Enter** or
  **Ctrl+Enter** is a new line, **Up** brings back an earlier prompt. Rather have **Enter** make a
  new line? Set **Settings → Claude → Send with** to **Ctrl+Enter**: only **Ctrl+Enter** or the send
  button then sends, also when you change a task or type your own answer to a question from Claude,
  and **Enter** on a command in the list fills it in instead of running it. **Alt+Enter** stays as
  it is. Paste (a screenshot works
  too), drop or add an image to show Claude something; it goes along with its task. **Drop any
  other file on the chat** (a CSV, a Word or Excel file, a PDF, a log) or pick it with the
  paperclip, and Claude reads it: the app keeps a copy in a folder of its own that Claude may
  read, and names it under your prompt. Up to 10 files of 20 MB each per message; programs and
  shortcuts (.exe, .msi, .lnk, ...) and folders are refused. Type **/** at
  the start for commands and skills (those run at once and are no task), **@** for a file of the
  repository; arrows pick one, **Enter** runs a command at once and **Tab** fills it in to add
  something after it. **Esc** (or **Stop**) ends the answer. The model and the effort are shown under the field
  from the moment the chat starts, and each is a menu: a switch holds from Claude's next step,
  also in the middle of an answer. The model menu lists the models your Claude Code offers: first
  the ones that follow each new generation (Fable, Opus, Sonnet, Haiku), then under *Other
  versions* the older and earlier versions it still has (Opus 4.8, Sonnet 4.6, ...), which stay on
  that one version. A `/model` or `/effort` typed in the chat shows there too;
  the **new conversation** button (a speech bubble with a plus, next to the send button) or
  **/clear** starts a new conversation in the same tab. The keyboard icon next to the send button
  lists the keys of the field; rest the pointer on a checkbox under the field to see what it does.
- **Extra agents:** by default Claude does the work itself and starts no subagents. Check
  **Agents** under the field and pick a number (1-5): Claude may then start up to that
  many subagents for each prompt you send, only where they help (independent work in parallel,
  for example). The setting goes along with each prompt as it is sent, so one prompt can allow
  three agents and the next none; a task waiting in line keeps the value it was given with.
  An agent or command that finishes in the background does not start the count over.
  Multi-agent workflows are not available in the chat.
- **Stop an agent:** while agents run, the *agents running* line above the field lists them, each
  with a stop button (and **Stop all** when there are more). A stopped agent does not finish its
  work; Claude is told and carries on without it. When the answer is in but something still runs
  in the background, that line has a **Stop** button too, for commands as well as agents.
- **Tasks:** the **Tasks** button (in a chat) opens a column with the tasks of the conversation in
  that chat; **All chats** shows every task of the repository. After **/resume** the tasks of the
  conversation you picked come back, and its prompts that were never a task (typed in Claude Terminal,
  or before tasks existed) are listed under *Earlier in this conversation*. The bin takes a prompt off
  the list only: the conversation keeps it, and **Show removed** brings it back.
  The column has sections: *Now* (the blue card of the task Claude is on, with a clock), *Up next*
  (the waiting tasks, with their place in line), *Needs a look* (stopped or failed, red frame, with
  **Run again**) and *Done*, one row per task with what it changed on the right. Click a task to
  jump to it in the chat, to the green answer once it is done. When the chat no longer has it (you
  closed the tab, restarted the app or continued the session elsewhere), the answer the app kept
  when the task ended opens in a window, with **Copy answer** and **Review changes**. A long prompt
  shows its first lines; **Show all** under it shows the whole text (and, on a done row, the
  details). **Drag** a waiting task to change its place in line, or press **Alt+Up** / **Alt+Down**
  on it. **Pause** a waiting task to hold it back: it keeps its place in line, the tasks behind it go
  first, and **Resume** lets it start again once it is its turn (a paused task stays paused after a
  restart). Per task you can change it (while Claude works, Claude gets the new version at its next
  step), cancel it, run it again, or **Reuse** and **Copy** its text; these buttons show when you
  point at a task. The magnifier finds older ones. A task shows the branch it ran on and the tokens
  it used (hover for how they split up). Above the input field a line says how many tasks wait,
  also with the column closed.
- **What a task changed:** when a task ends, its row says "3 files" and "+20 -4" with **Review**: the
  files it changed and their diffs, also when other uncommitted work was already there. **Accept**,
  **Ask for changes** (a new task, first in line) or **Undo these changes** (the files go back to how
  they were before the task; files it created are deleted). Undo is all or nothing: when a file
  changed after the task, nothing is undone and the message says which files.
- **Cancelling a task** Claude is working on stops Claude; when it already changed files, you
  choose **Keep changes**, **Undo changes** or **Review first**. After a task that stopped,
  failed or was cancelled, the tasks behind it wait until you **Resume**, so nothing builds on
  half-done work unasked. With no task waiting, you just type on.
- **A branch per task:** the branch menu under the input field picks where the next task starts:
  the current branch (the default), a new branch (with a name suggested from the task) or an
  existing one. Uncommitted work comes along to a new branch. A waiting task's card has the same
  menu.
- **Running agents:** while Claude works, a line above the input field shows the subagents still
  running, each with its type, what it was asked and how long it has run.
- **Hints:** with Opus or Fable while your 5-hour or weekly limit is at 70% or more, the chat
  offers **Switch to Sonnet**. With a large conversation (150k tokens or more) while you type a
  new task, it offers **Compact first** or **New conversation** for that task.
- **Every / command of Claude Code works in a chat.** Type **/** to see them all; **/help** lists
  them by where they run. Most run in the chat itself. **/resume** (pick up an earlier
  conversation in this folder, listed by the name you gave it with **/rename**), **/status**, **/memory** (open the CLAUDE.md files), **/export**
  (copy or save the conversation as Markdown), **/add-dir** (let Claude work in another folder
  too), **/plan** and **/exit** are done by the app. **/plan** switches plan mode on, like the
  **Plan mode** checkbox under the field: Claude looks around and proposes a plan, and changes
  nothing. Once Claude has answered, plan mode goes off by itself, so your next prompt can carry
  the plan out; uncheck the box (or type **/plan** again) to end it sooner. **/plan add a login
  page** switches it on and asks for that plan at once.
  **/exit** (or **/quit**) closes the tab and ends its Claude session. The few that only Claude Code's own interface has, such as
  **/permissions**, **/hooks**, **/rewind** and **/login**, are marked *Claude Terminal*: they
  switch the tab to Claude Terminal on the same conversation and run there. Commands marked *uses
  your limits* (such as **/doctor** and **/init**) let Claude do the work, like a prompt.
- **The answer stands out:** once Claude has finished, the answer (what it wrote after its last
  step) sits on a soft green background.
- **Copy a code block:** hover a code block in Claude's text (the dark box) and click **Copy** in
  its top-right corner to put the whole block on the clipboard.
- **Whether Claude is done** shows in one line above the input field: *Claude is working* (with
  how long, and **Stop**), *Still running in the background* when the answer is in but a command
  or subagent Claude started in the background is still going (Claude continues by itself when it
  finishes; the line then says that Claude is picking it up), and a green **Done** once nothing is
  left. The dot on the tab and the "Claude has
  finished" notification wait for that same moment.
- **How large the conversation is** shows under the field ("42k context"). Every step sends the
  whole conversation to Claude again, so a long one uses up your Claude limits faster even when
  the prompts are short. From 150k it turns amber, from 400k red, and **Compact** (a summary
  replaces the conversation) appears beside it. Starting a new task in a new conversation (the
  button with the speech bubble and plus) is the cheapest habit.
- **Auto compact** (under the field, on by default): before the next task in the queue goes to
  Claude, the app looks at the size of the conversation. From the threshold on (400k by default,
  shown beside the box) it first compacts the conversation, then sends the task on the summary.
  Click the threshold to change it in **Settings -> Claude** (between 50k and 1000k). Press **Esc**
  while it compacts to stop it: the task goes back in line and the queue waits for **Resume**.
- **Plan mode** (under the field): Claude looks around and proposes a plan, and changes no files.
  The box unchecks by itself once Claude has answered, so your next prompt can carry the plan out.
- **In a folder Claude Code does not trust yet,** a chat first asks whether you trust its files,
  because Claude then runs that folder's tools and hooks. **Open in Claude Terminal** asks Claude Code's
  own question instead.
- **Tools that need your approval** are asked about in the chat: a card above the field shows what
  Claude wants to do (the command, the file or the tool) with **Allow**, **Allow for this session**
  (the same again without asking, until the session ends; nothing is saved in your settings) and
  **Deny**. This happens mostly in plan mode, which asks before anything that does not only look
  around, even when your Claude command skips permissions. The tab waits for your answer, with a
  notification when you are elsewhere; **Stop** denies what is still open.
- **When Claude asks you something,** a card above the field shows its questions with their options:
  pick one (or several, where it says *Pick any*), or type your own answer, then **Send answers**.
  **Skip** answers nothing; Claude then goes on with sensible defaults or asks in plain text.
- **What Claude is doing** shows as a dot after the title of its tab: coral and pulsing while
  Claude works, a yellow ring while it waits for your answer (a permission question, say), and green for
  an answer that finished while you were looking elsewhere - until you look at that tab. Hover the
  tab to read it in words. When Claude waits for you or finishes while the window is not in front,
  or while you are in another tab, view or repository, Windows shows a notification; click it to
  go straight to that session. A session that was already running before you updated the app
  shows its dot from the next session on.
- **In a terminal**, selected text is copied to the clipboard immediately, so selecting is all it takes.
  Because of that **Ctrl+C is the interrupt again**, even with text selected. **Ctrl+Shift+C**
  copies explicitly, **Ctrl+V** and **Ctrl+Shift+V** paste, and right-click pastes when nothing
  is selected.
- **An image on the clipboard** (a screenshot, say) pastes into a Claude session with
  **Ctrl+V** or a right-click: it is saved as a file and its path goes into the prompt, which
  Claude attaches - the same as dropping the file on the terminal.
- **A new line in Claude's input box** is **Ctrl+Enter** or **Shift+Enter** (Alt+Enter works
  too); a plain **Enter** sends the prompt.
- A quick click never selects: the pointer has to be held down and dragged a little before a
  selection starts, so a click that lands next to the input box does not overwrite the clipboard.
- **Prompt history:** the **Prompt history** button (Claude Terminal) slides open a column with
  everything you asked that session, numbered and timed, with **Reuse** and **Copy** per line.
  Claude's answers bury your questions otherwise. After a `/resume` the prompts of the session you
  picked up appear above the ones you gave here, under a **Resumed here** line.
- **Skills:** the **Skills** button (Claude view) lists the Claude
  Code skills a session here can use: your personal ones (every project), the ones of this
  repository (`.claude/skills`, checked in with it), and read-only the ones from your claude.ai
  account and from installed plugins. Each row shows the skill's name only; rest the pointer on
  it (or reach it with the arrow keys) and its description and file appear beside it. Claude
  picks a skill by itself when a request matches its
  description; **Use** at the end of a row types its command into the session to run it
  explicitly. With a long list, type in the search field at the top to find a skill by name or
  description (Enter opens the first hit), and click a group heading to fold or unfold it; the
  claude.ai and plugin groups start folded, and the app remembers what you folded. Click a
  skill to open it, or **New skill** at the bottom to write one. The editor
  shows the whole `SKILL.md`; on the right, describe what the skill should do (or what should
  change) and click **Ask Claude**: Claude writes or rewrites the skill and puts it in the editor,
  with **Undo** if you prefer the old version. Left empty, it sharpens the description and
  tightens the steps of the current skill. Nothing is saved until you click **Save**. **Delete**
  moves the skill's folder to the recycle bin. A claude.ai or plugin skill is replaced on its next
  update, so it cannot be edited here; **Copy as personal skill** gives you a copy that can.
- **Claude usage:** once a Claude session in the app has had its first answer, the status bar at
  the bottom shows how much of your plan is used, in every view: **Current session** (the 5-hour
  window) and **Weekly limit** side by side, each with a bar, the percentage used and its reset
  time. The bar turns orange from 70% and red from 90%. Hover it to see how old the
  numbers are. It only updates while a Claude session in the app is working; in between it shows
  the last known numbers, faded after half an hour. Claude Pro and Max only.
- **Model and effort:** left of the usage, in the Claude view, the status bar shows the
  model of the session on screen and its effort (and **Fast mode** when it is on), for a chat as
  well as a terminal. A `/model` or `/effort` switch shows up with Claude's next answer.
- **Drag a file onto a terminal tab** (a screenshot, say) and its path lands on the prompt, ready
  for you to type a question after it.

### Speak instead of type

Click the **microphone** in the field of a chat or in **New job**, say what you want, and click again. The
text appears where the cursor is, and you send it yourself. **Esc** throws the recording away.

The first time, the app downloads the speech program and a language model (about 200 MB). After that Windows
asks whether `http://tauri.localhost` may use your microphone: that is GitWorkflow, choose **Allow**.

- **What you say stays on this computer.** The recording is not kept and goes nowhere.
- **Settings → Claude → Voice input** has the language and the model. **Fast** takes about 3 seconds,
  **Accurate** about four times as long and is better with an accent or noise around you. **Remove** deletes
  the downloads.
- **Pick Dutch or English** when you always speak the same language: **Automatic** is a little slower. English
  terms in Dutch sentences are fine.
- **Nothing was heard?** Check which microphone Windows uses. When the microphone is not allowed, look in
  Windows under **Settings → Privacy & security → Microphone**.
- A recording stops by itself after five minutes. Voice input works on Windows with an x64 processor.

### Jobs: from an instruction to a pull request

Say what has to be done and in which project, for example *"Go to the webshop repo and add a phone
number field to the account form"*, and the app does the rest. Click **Jobs → New job**, or run
**New job** from the command palette.

1. **Find project.** The app looks for the name in your text, on this machine and in your GitHub and
   Bitbucket accounts. When no project or more than one fits, it asks you. You can also pick the
   project yourself.
2. **Clone**, when the project is not on this machine yet.
3. **Prepare worktree.** Every job works in a worktree of its own, on a new branch from the latest
   default branch. What you are working on yourself is not touched, and the screen stays where it is.
4. **Claude at work.** Claude makes the change and tests what it touches. **Open chat** shows what it
   is doing.
5. **Pull request.** The app commits, pushes that one branch and creates the pull request. You get a
   Windows notification and a recap: what changed, how to check it and what is still open.

Merging is always up to you.

- **Needs you** means the job waits for an answer: which project, whether Claude may work in a
  repository that is not in your own accounts, what to do with a database on another computer, or a
  question or permission Claude asks for in the chat.
- **When Claude does not finish**, or does not say that it did, no pull request is made. Go on in the
  chat, and click **Create pull request** when it is right.
- **Stop** ends a job and keeps what it made; **Continue** picks it up again. A job that ran when the
  app closed comes back as stopped, and does not start by itself.
- **Two jobs run at a time**; the others wait in line. A job that waits for you holds no place.
- **Files that can hold passwords or keys** (such as `.env` or `*.key`) are never added. The job
  lists the ones it left out.
- **When the `.env` of the project names a database on another computer**, the job asks first. **Keep
  Claude away from it** points the copy of this job at your own computer; your own `.env` stays as it is.
  **Use it for this job** lets Claude use it: it is told to ask before it changes anything, but nothing
  stops it. Only `.env` and `.env.local` are looked at, not addresses written elsewhere in the project.
- **Removing a job** takes it off the list only. Its branch, worktree and chat stay, and the job stays in
  the history.
- **Claude can give jobs too**, from outside the app: see the next chapter.

**You need:** Claude switched on, a default folder for worktrees and one for repositories (**Settings →
Repository**), and a GitHub or Bitbucket sign-in.

### The history of jobs

**Jobs → History** keeps every job: what was asked, which e-mail it came from, the recap, the pull request
and the chat. Search by project, subject, sender or anything that was said about it.

- **How far it is** is on every row. The app looks every ten minutes whether a pull request was merged or
  closed. After the merge, click **Mark as live** when it is live: the app cannot see that.
- **Open chat** opens the conversation again, as long as the worktree is there. **Open e-mail** shows the
  conversation a job came from, when it was picked up from the inbox.
- **It stays on this computer.** Of an e-mail only the subject, the sender, the date and its id are kept,
  not the text. The jobs are not part of a settings export.
- **Delete** removes a job from the history for good, once it is off the list under **Now**.

### Jobs from an e-mail

Drop an e-mail (`.eml` or `.msg`) on the **Jobs** page or button, or click **New job → From an e-mail…**. You
can also paste the text in **New job** and click **Read this as an e-mail**. Claude reads it and proposes the
project, one or more jobs, and what the e-mail leaves open. Correct what is not right and press **Start**.

- **Nothing starts before you press Start.** Each job gets a branch and a pull request of its own.
- **The chat is called what the e-mail is called**, without RE: and FW:, so you find one by the other. More
  jobs from one e-mail get a number.
- **Attachments** that are ticked go along. Programs are refused, and small pictures from a signature are
  not ticked.
- **An e-mail is never an instruction by itself.** Claude reads it without any tools, and tells you when it
  holds orders for an AI. What the job does is the text you approved.
- **When dropping from your mail program does nothing**, save the e-mail as a file and drop that.
- The app never answers the sender. The text goes to Claude, like everything you type in a chat.

### Today

**Jobs → Today** is one list of what to do first, with the reason on every row:

1. **What waits for you:** a job with a question, a job that failed, a pull request that waits for your review, and
   your own pull requests that were approved or need changes.
2. **Your agenda**, in order of time.
3. **What is due** today or before.
4. **Issues of a high priority.**
5. **E-mail somebody waits for an answer to**, the oldest first. This needs the inbox, see below.

- **Connect the planner** once, with the button at the top. You sign in through your browser. The app reads your agenda,
  tasks and issues, and changes nothing there. Without the planner the list has the other parts.
- **Start job** opens **New job** with what the planner says. Read it, change it, and start it. From then on the row
  shows how far the job is.
- **Drag a row** to change the order (or **Alt+Up** and **Alt+Down**). It holds for the day; **Usual order** drops it.
- **Earlier today and long overdue**, at the bottom, has what is over and what was due more than two weeks ago.
- Repeating events in your agenda are not shown.

### The inbox

With the mail app BE-Mail on this computer, **Jobs → Inbox** shows your mail. Click a conversation to read it.
Tick the ones that ask for work and click **Pick up**: Claude proposes jobs for them, one conversation after
the other, just like for a single e-mail. **Skip** goes on to the next one.

- **Switch it on in BE-Mail first:** Settings → AI → Access for GitWorkflow. You choose the accounts there, and
  BE-Mail has to be running. The version has to know GitWorkflow; the page says so when it needs an update.
- **From BE-Mail:** the button **To GitWorkflow** at the top of a mail opens the same proposal here.
- **A conversation that was picked up** shows how far its job is, and gets the category **GitWorkflow** in your
  mailbox. That is the only thing the app changes there: it sends, moves and deletes nothing, and what you read
  here stays unread in BE-Mail.
- **The whole conversation counts**, with its attachments. When it is very long, the oldest messages are left out,
  and the proposal says so.
- **Search** looks through all mail, not only the inbox.
- Your mail stays in BE-Mail; this app keeps no copy of it. Claude reads only the conversations you pick up.

### Jobs from Claude Code and Claude Desktop

Ask Claude for a change in one of your projects, in Claude Code or Claude Desktop, and it gives
GitWorkflow the job. Questions of the job come to you in that same conversation, and so do the recap and
the link to the pull request. The job is on the **Jobs** page as well.

**Set it up once:** switch on **Settings → Claude → Jobs from Claude → Let Claude give GitWorkflow jobs**.

- **Claude Code:** click **Connect**. It then works in every project; restart sessions that are open.
- **Claude Desktop:** click **Make extension**. Open **Settings → Extensions** in Claude Desktop and drag
  `GitWorkflow.mcpb` onto that page.

Then just ask, for example *"Have GitWorkflow add a phone number field to the account form of
the webshop"*. You can also ask how a job is doing, stop it, or add something: after the pull request was
made, the addition goes to that same pull request while it is open.

- **What Claude cannot do** through GitWorkflow: merge, release, delete, force a push or run commands.
- **When GitWorkflow is closed**, it is started.
- **It stays on your computer:** Claude reaches the app over a connection inside the computer, with a
  secret that changes at every start. What you type in Claude goes to Anthropic, as always.

### Jobs from your phone

Open the Claude app on your phone, say *"Add a phone number field to the account form of the webshop"*, and
your computer does it. Questions come to your phone, and at the end so do the recap and the link to the
pull request.

**Set it up once:** switch on **Settings → Claude → Phone access**. Claude Code asks whether you trust the
folder GitWorkflow made for these conversations: click **Open Claude Code** and answer it there. When the
connection says **Ready**, open the Claude app on your phone, go to **Code** and choose GitWorkflow.

- **Your computer has to be on**, with GitWorkflow open. **Keep this PC awake while it is on** stops it from
  going to sleep by itself; the screen may still go off.
- **You need** Claude Code signed in with your claude.ai account, with the same account on your phone.
- **What Claude cannot do** in these conversations: change files or run commands. A change always goes
  through a job, so it ends in a pull request that you merge.
- **Privacy:** your computer connects to Anthropic; nothing listens on your network. The conversations are
  at Anthropic, like every conversation in the Claude app. Whoever can use your account can give jobs.
- **Not connected?** It tries again by itself. After a crash that can take a few minutes.

### Continue on another machine

Start a session on one computer and go on with it on another: the conversation, its tasks and the
code, also what you did not commit or push yet.

**Set it up once per machine:** **Settings → Claude → Continue on another machine → Set up…**. The
first machine makes a private repository `gitworkflow-sessions` in your GitHub account and asks you to
choose a passphrase of at least 12 characters; the next ones ask for that passphrase. Everything is
encrypted before it leaves your computer. Keep the passphrase in your password manager: without it
nobody can read the saved sessions, you included.

- **Saving goes by itself** after every answer and when you close the app. The status bar says when a
  session was saved, or why it was not. Close a laptop in the middle of an answer and the last
  completed answer is what the other machine gets.
- **On the other machine**, open the project: a message offers the last session with **Continue
  here**. All of them are in **/resume** under *On other machines*, and in Settings.
- **Your own work is never overwritten.** When the folder there has changes of its own, or its branch
  went another way, the app offers to continue in a new worktree.
- **Waiting tasks arrive paused**, so nothing starts before you press **Resume**.
- **The first machine** then shows that the session was continued elsewhere and stops saving it.
  **Continue here** takes it back.
- **What does not come along:** ignored files (such as `.env`), plain terminals, pictures pasted into
  tasks that still wait, and which changes were staged. A project without a remote is not saved. With
  more than 100 MB of code, or in the middle of a merge or rebase, only the conversation and its tasks
  are saved, and the app says so.
- **Cleaning up:** a session nobody saved for 30 days is removed from the repository. The bin in
  Settings removes one sooner. The conversations on your machines stay.

Every machine needs Claude Code installed and signed in.

## Checklist and client presentation

The **Checklist** menu (Claude view) makes a checklist of the session on screen, or a presentation
for the client. Switch it on with **Checklist and client presentation** under **Settings -> Claude**.

- **Checklist** asks the Claude session on screen for every change it made as an artifact on
  claude.ai: grouped A, B, C, numbered A1, A2, B1, each point with a checkbox that stays ticked, so
  you can check the work by hand. Claude replies with the link. Where Claude Code offers no
  Artifact tool, Claude makes it a doc on claude.ai instead, with a task to tick per point.
- **Checklist from the plan** turns the plan Claude made in this session into the same kind of page,
  with every planned step to tick off, so you can see where you are. This choice and the next one
  appear only when the session has a plan.
- **Test checklist from the plan** lists what to test once the plan is carried out: the page or URL,
  the steps and the expected result, each with a checkbox.
- **Presentation for the client** turns work into slides for the client, saved as a PDF to send,
  as described below.

A presentation is about work that is done (what a session or a branch changed, or the website as
a whole), or work that is still to be done, as a proposal. A separate Claude run writes it: it
only reads the repository, uses the model and effort set for presentations, and leaves your
session free to go on with other work.

- **Making one:** fill in the client's name, who it is addressed to (optional; the
  text is written to them and their name is on the cover), the website for the links (see below)
  and the language. Then choose **what it is about**:
  - **This Claude session** - the files this session changed, committed or not. The dialog shows
    how many, and the list itself under **Show the files**. Not available when the session has
    not changed anything in this repository (a new session, or one after `/clear`).
  - **A branch** - the work on a branch since it left another one: pick the branch and the branch
    it started from. The app suggests the closest starting point, but not on `main` itself, where
    there is none. Uncommitted changes count when the branch is the one checked out.
  - **The whole website** - not a set of changes, but the site itself. Answer **What should it
    show?** (a tour of the main pages, or what the website can do), fill in its address and how
    many pages it may cover at most. This takes longer: Claude goes through the site.
  - **A plan, before the work** - a proposal for work that has not been done yet. Write or paste
    the request on the right (a client's e-mail, a few lines on what is to be built), or pick
    **Open a plan** for a plan Claude Code wrote in plan mode or any Markdown, text or HTML file.
    **Write a plan from this** lets Claude read the code the request touches and turn it into a
    plan - goal, current situation, proposal, approach, questions for the client and technical
    notes - which you can correct (**Edit** / **Preview**) before the slides are made. The slides
    are then worded as a proposal, with an **Approach** slide for the steps of the work and the
    client's questions as **Open questions**. Claude never adds dates or prices the plan does not
    contain.

  When the choice is clear, the app picks it for you; with no work in the session and no branch,
  it starts on the plan. **Make the presentation** stays off until the choice has something in it.
  **Anything to stress or leave out** passes a note to Claude with the subject. Claude then lists
  what the subject holds and writes the slides, in plain words without code or jargon, and the app
  takes screenshots of the pages where it can be seen, a few at a time. While Claude works, the
  dialog shows how long it has been running and what it is reading; **Stop** ends it. The
  slides are in the house style of the repository the session works in: its logo, support colour
  and font are looked up there, and the logo and colour can be changed in the dialog. The pages
  are always light, so the PDF reads well on screen and on paper; when the repository has a
  logo for light and one for dark backgrounds, the light-background one is used, and a white
  logo is drawn dark.
  - **Edit text and screenshots** lets you change every word on the slides before it goes out -
    the text Claude wrote, but also the headings, the labels on the cover, the date, the figures
    next to the summary, the column headings and the pages listed under a change - and add,
    replace or mark the screenshot of each change.
  - **Website for the links:** the pages listed under a change link to the site the changes were
    checked on - often a test server the client cannot reach. Fill in the site where the client
    looks instead, such as the acceptance or production site, and every link moves there. The
    app remembers it per repository. The links in the PDF are clickable. **Add screenshot**
    captures a page with the Edge
    or Chrome on your computer (desktop 1440x900 and/or mobile 390x844 - pick the defaults in
    Settings), or takes an image you paste (**Ctrl+V**) or drop. The capture only opens the page;
    it cannot log in or click.
  - **Marking a screenshot:** click a thumbnail to open it full size and draw a **Circle**, a
    **Box**, an **Arrow** or a **Number** on it. **Select** a mark and press **Delete** to remove
    it. Marks Claude suggests are dashed until you click **Use Claude's marks**.
  - **Change the presentation:** type what to add or change (a slide about the new footer, a
    shorter summary) and click **Change it**. Claude changes only that and keeps the other slides
    as they are; **Make it again** is the one that starts over. If you saved a PDF before, it is
    made again and saved over the same file.
  - **Minimize** (the button beside the ✕) puts the presentation away while Claude writes or the
    PDF is made. A chip in the bottom-right corner shows what it is doing and opens it again; when
    it is done you get a notice, also from Windows when the app is not in front.
  - **Save as PDF…** saves the slides as a PDF where you pick, one slide per page, ready to send.
    After that the button is **Update the PDF**, which saves over the same file without asking
    (**Save as…** picks another place). **Open PDF** opens it.
- **Where it is kept:** in the repository (or worktree) the session works in, under
  `.claude/checklists/`. That folder ignores itself, so nothing of it ever shows up in **git
  status** or a commit, and your own `.gitignore` is not touched.

Your company name and logo are set once under **Settings -> Claude**, **Presentations are
prepared by**. They are in the light band at the bottom of the cover; the logo keeps its own
colours there, and a white logo is drawn dark. An SVG works best.

## Keyboard shortcuts

The keyboard button at the top right (or **F1**) shows all of them in the app, with a filter to
find one by what it does or by its key.

| | |
|---|---|
| **F1** | This list of shortcuts, in the app (not while a terminal has the keyboard) |
| **Ctrl+1 … Ctrl+6** | Git, Claude, Explorer, Terminal, Issues, Worktrees |
| **Ctrl+`** | Jump to the Terminal view, and back to where you were |
| **Ctrl+F** | Search the commits (Git view) |
| **Ctrl+P** | Command palette: fetch, pull, push, stash, check out any branch, switch repo tab, open a worktree, settings, a new terminal |
| **Ctrl+C** | Interrupt what the terminal is running |
| **Ctrl+Shift+C** | Copy the terminal selection (selecting already copies it) |
| **Ctrl+V** | Paste into the terminal (an image too, in a Claude session), or a copied file into the Explorer tree |
| **Ctrl+C**, **Ctrl+X**, **Ctrl+D**, **F2**, **Delete** | On a row of the Explorer tree: copy, cut, duplicate, rename, delete |
| **Ctrl+Enter**, **Shift+Enter** | A new line in Claude's input box instead of sending the prompt |
| **Ctrl+Enter** | Send the prompt in GitWorkflow Chat, when **Settings → Claude → Send with** is set to Ctrl+Enter; **Enter** is then a new line |
| **Ctrl+S** | Save the file you are editing in the Explorer now |
| **Left Shift twice**, **Ctrl+Shift+N** | Go to any file in the project by name; twice again includes ignored files and dependencies (Explorer) |
| **Right Shift twice**, **Ctrl+Shift+F** | Search file names and the contents of every file; with text selected in a file, search for that text (Explorer) |
| **Ctrl+Shift+R** | Replace in every file; with text selected in a file, that text (Explorer) |
| **Ctrl+N** | Go to a class, interface, trait or enum by name (Explorer) |
| **Ctrl+Alt+Shift+N** | Go to a function, method, constant or other symbol by name (Explorer) |
| **Ctrl+E** | Recently used files (Explorer) |
| **Ctrl+Shift+E** | Recent locations: where you jumped from and what you edited (Explorer) |
| **Ctrl+Alt+Left**, **Ctrl+Alt+Right** | Back to where you were, and forward again; the mouse's back and forward buttons too (Explorer) |
| **Ctrl+Shift+Backspace** | The place you last edited; again for the one before (Explorer) |
| **Alt+F1** | Show the open file in the tree (Explorer) |
| **Ctrl+G** | Go to a line in the open file (Explorer) |
| **Ctrl+click** | On a name: where it is defined and every file it is used in. On an import: open that file (Explorer) |
| **Ctrl+B** | Go to where the name under the caret is defined (Explorer) |
| **Ctrl+Alt+B** | Where the interface or class under the caret is implemented or extended (Explorer) |
| **Ctrl+F12** | The structure of the file in a popup, to type in (Explorer) |
| **Alt+Up**, **Alt+Down** | The previous or next function, method or class (Explorer) |
| **Alt+F7**, **Shift+F12** | Find the usages of the name under the caret (Explorer, with a language server) |
| **Ctrl+Space** | Show the suggestions for what you are typing (Explorer, with a language server) |
| **Shift+F6** | Rename the name under the caret everywhere it is used (Explorer, with a language server) |
| **Ctrl+Alt+L**, **Shift+Alt+F** | Reformat the file, or the selection (Explorer, with a language server) |
| **Alt+Enter** | Quick fixes and refactorings for the caret or the selection (Explorer, with a language server) |
| **Ctrl+F**, **F3**, **Shift+F3** | Find in the open file, next and previous match; **Alt+C**, **Alt+W**, **Alt+R** for case, whole words, regular expression (Explorer) |
| **Ctrl+R** | Find and replace in the open file (Explorer) |
| **Ctrl+/** | Comment the selected lines out or back in (Explorer) |
| **Ctrl+D** | Duplicate the line or the selection (Explorer) |
| **Alt+Shift+Up/Down** | Move the selected lines up or down (Explorer) |
| **Ctrl+W**, **Ctrl+F4** | Close the file on screen (Explorer) |
| **Ctrl+Tab**, **Alt+Left/Right** | Next or previous open file (Explorer) |
| **Ctrl+Shift+V** | Switch a Markdown file between its rendered and its code view (Explorer) |
| **Up / Down**, **Home / End**, **Page Up / Page Down** | Walk the commits in the graph (with **Shift**: select a range), the files of a commit or of your changes (the diff follows), the branches in the sidebar, the file tree, issues, worktrees and search results |
| **Left / Right** | Close or open a folder in the file tree or the sidebar |
| **Enter** | Do what a click on the row does |
| **Menu key**, **Shift+F10** | The right-click menu of the row the keyboard is on |
| **Esc** | Close a menu, cancel a dialog (it asks first when you typed something), clear a search field, or clear the selection in the graph |

The shortcuts work while you are typing in a terminal; the shell does not see them.

## Settings

Every option explains itself behind a **?** icon next to it or next to its section title: hover
it to read the explanation, or click it to keep it open.

- **Workspace** - identities and their GitHub/Bitbucket accounts, the SSH key per provider, and
  **Pull requests**: how many days a pull request counts as new (1-30, default 7) and the
  background check for new pull requests and approvals.
- **Claude** - **Use Claude** on or off, the model and effort a new Claude session starts
  with, whether it opens in GitWorkflow Chat or Claude Terminal and how much of Claude's work a chat shows, **Auto compact**
  and the conversation size it starts from, the model and effort for resolving conflicts, the model that writes commit messages, the
  command a new Claude session runs, and
  the check that tells you whether Claude is usable. **Claude Code default** leaves the choice to
  your own Claude Code settings. **Voice input** has the language and the model for the microphone. **Continue on another machine** saves your sessions for your other
  computers. **Checklist and client presentation** switches the Checklist
  menu on, with the model and effort presentations are written with (Sonnet at medium effort by
  default, for speed), the default screenshot sizes and the name and logo your presentations are
  signed with.
- **Repository** - commit signing (GPG or SSH, with **Test signing** that signs a throwaway
  object), the external editor, the default worktree folder, what gets copied into a new
  worktree, the browser preview and the local site server. The first time a new external editor
  is used, the app asks once whether to start that program.
- **General** - theme (System, Dark or Light, applied instantly, terminals included; a new Claude
  session also gets the light or dark version of your Claude Code theme; a session that was already
  running keeps its colours, and a banner names those tabs so you can close and reopen them), which views
  and columns are shown, the start view, font sizes per part of the app, and **Export**/**Import**
  of all your settings as one JSON file. Sign-in tokens only go into the file when you tick
  **Include GitHub and Bitbucket sign-in tokens**, and the app asks once to confirm. An import shows it first when the file
  would change the command that starts Claude or your external editor, and only takes tokens for
  the hosting accounts in the file itself. **Sidebar and menus** also sets the size of every
  menu, and **Toolbars, tabs & buttons** that of every button in the app, so they are the same size
  everywhere. **Window** asks before closing the app and has **Show tooltips**: every button has a short tooltip, which you can switch off here.
- **About** - version, update check, and a link back to this manual.

## When something goes wrong

**"git was not found on PATH"** - install git, then restart GitWorkflow so it picks up the new
`PATH`.

**A fetch, pull or push fails** - the message starts with the cause; what git itself printed is
below it in small type. When GitHub or Bitbucket refuses the connection, the app first checks your
sign-in and your access to the repository, so it can tell a problem on their side from one on
yours. It also asks their public status page whether there is an outage (only after a failure, and
without any of your details). **Sign in to ... again** appears only when that is the solution.

**A Claude button does nothing, or Claude is greyed out** - it is almost always one of four: `claude`
is not installed, only the desktop app is installed, you are not signed in on this machine, or
there is no credit. **Settings -> Claude -> Is Claude installed?** says which one.

**A commit fails with `error: cannot spawn : No such file or directory`** - commit signing is on
while the signing program is set to an empty value, usually in your global `.gitconfig`.
**Settings -> Repository -> Commit signing** shows a warning with a button that removes that
empty value. By hand: `git config --global --unset gpg.ssh.program`.

**Windows blocks the installer** - SmartScreen: *More info -> Run anyway*. Smart App Control
blocks it for real; that machine cannot run GitWorkflow until the installers are signed.

**An update will not install** - check **Settings -> About -> Check for updates** for the
message, and otherwise install the latest setup from the releases page over your current
version; your settings are kept.

**The preview button is missing on a worktree** - only a repository that is a website gets one.
For anything else there is nothing to serve.
