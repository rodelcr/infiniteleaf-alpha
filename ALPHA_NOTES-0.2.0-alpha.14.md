# InfiniteLeaf 0.2.0-alpha.14: tester notes

This is the first collaborator release of this open access Latex/Overleaf API tool, meant to help find bugs, refine the UI, and ensure a smooth tool that fills researcher's and student's needs. 

## 1. Definition
InfiniteLeaf is a local, Overleaf-like LaTeX editor: your files stay in a folder on
your disk, and it compiles with your own TeX install. This is the first internal alpha, unsigned, for a small group of colleagues. Expect rough edges, and please report them. These instructions are mostly written by Claude.

**Downloads** (from the release on the public [`infiniteleaf-alpha`](https://github.com/rodelcr/infiniteleaf-alpha) GitHub repo):

| File | For |
|---|---|
| `InfiniteLeaf-0.2.0-alpha.14-aarch64.dmg` | Apple Silicon Macs (M1 or later) |
| `InfiniteLeaf-0.2.0-alpha.14-x86_64.dmg` | Intel Macs (only if this release lists it) |
| `SHA256SUMS` | checksums; verify with `shasum -a 256 -c SHA256SUMS` in the download folder |
| `ALPHA_NOTES-0.2.0-alpha.14.md` | this file |

What is in this alpha:
- **New in alpha.14**
  - **Fixed: the PDF pane stayed empty on older macOS versions** ("Could not open .lo/build/main.pdf:
    undefined is not an object…"), even though the compile worked. The app's window uses the WebKit
    that comes with macOS, and the PDF viewer needed features only the newest one has. It now uses a
    viewer build made for older WebKit.
  - **The Dock icon is the same size as other apps'** on macOS 11-15 (it filled its whole square
    before).
  - **Bug reports name your WebKit version** next to the macOS version.
- **New in alpha.13**
  - **Fixed:** the cursor was black, and hard to see, in dark themes. It now takes the theme's cursor color
    (issue #4).
  - **The theme list closes** from its **×**, with Escape, or by clicking anywhere else (issue #5).
- **New in alpha.12**
  - **An expired Overleaf sign-in is always on screen.** When your overleaf.com sign-in lapses, the sync
    button, the sync panel and the review margin say "Overleaf sign-in has expired · Sign in to Overleaf…"
    until you sign in again (the app checks once a minute). Before, automatic sending quietly held every
    file. A push review made while signed out says so and waits for **Review again**.
  - **Edits not yet on Overleaf stay visible:** the sync button shows "↑N not sent" and the panel "N files
    not on Overleaf yet · Review and send" until they are sent, whatever closed the alert.
  - **Windows merged into tabs come back as tabs** after a quit, in the same order (issue #3).
  - **Reveal in Finder** on every file in the file tree (issue #2).
  - **Full screen** shows a **+** (new tab) in the top bar.
  - **Fixed:** Find (⌘F) opening over the push dialog; recovered versions that match the file on disk
    now clear themselves.
  - **Another fix for the page shifting up** under the title bar after a PDF double-click: the window
    itself can no longer scroll. If you still see it, please report it.
- **New in alpha.11**
  - **Mendeley, live:** Settings ▸ Connections ▸ Mendeley ▸ **Connect**, then sign in to Elsevier in your
    browser. InfiniteLeaf keeps a copy of your library up to date (about once a minute); the Zotero panel's
    search, `\cite{` completion and **Cite** use it, with Mendeley's citation keys. Your own library only
    (not groups). Guide: [Mendeley guide](https://github.com/rodelcr/infiniteleaf-alpha/blob/main/MENDELEY.md).
  - **Coauthors' edits merge into the file you are typing in** (no more Keep mine / Load disk version). Same
    lines changed on both sides: a card with **Use mine / Use theirs / Keep both**. Keeping yours over
    theirs holds that file for your review before anything is sent.
  - **Fewer, bigger pushes:** **Send my edits every** 5 s to 15 min (default 5 min), plus right away when
    you compile, close or quit. Adding text (new `.bib` entries) is never held back.
  - **Agent edits next to your typing** get the same **Use mine / Use the agent's / Keep both** cards
    instead of "edit by hand or Revert"; Accept all no longer skips silently.
  - **Review and Editing ▾ always stay in the file bar** (the file name shortens in a narrow window).
  - **Settings ▸ Editor ▸ Math preview size.**
  - **Agents** can edit your own Overleaf comments and delete threads you started (under the agent
    permission for Overleaf review); a compile that rebuilt nothing now says "up to date".
  - **Fixed:** the page shifting up (top bar hidden) after a PDF double-click near the end of a file;
    Tab moving focus out of the editor (issue #1).
- **New in alpha.10**
  - **Mendeley, through a BibTeX library file.** Export your library from Mendeley Reference Manager
    (Export ▸ BibTeX), then Settings ▸ Connections ▸ **Mendeley (BibTeX library file)** ▸ **Choose
    library file…**. The Zotero panel's search, `\cite{` completion and **Cite** use it like Zotero (also
    with Zotero closed), with Mendeley's citation keys. Export again after adding references; the app
    notices within seconds. No live connection to your Mendeley account yet. Guide:
    [Mendeley guide](https://github.com/rodelcr/infiniteleaf-alpha/blob/main/MENDELEY.md).
  - **Review and Editing ▾ are never hidden.** When they cannot work (comments off, project not linked,
    read-only, signed out), they are greyed out; click one and it says what is missing, with a button
    that takes you there.
  - **Edit and delete your own Overleaf comments**: a message's ⋯ menu ▸ **Edit** / **Delete**; deleting
    the first message of a thread you started removes the thread, as on Overleaf.
  - **Tab and Shift+Tab as on Overleaf**: Tab adds spaces to the next 4-column stop (or indents every
    selected line), Shift+Tab unindents, and Tab accepts an open completion. Esc then Tab leaves the editor.
  - **Fixed:** "The PDF is older than your edits" no longer stays after a recompile when latexmk had
    nothing to rebuild.
  - The **+** for a new tab is asked to stay visible in full screen (⌘T always works).
- **New in alpha.9**
  - **Draw a symbol, recognized by Detexify.** The Symbols panel now matches your drawing against
    Detexify's real handwriting samples (about 1,100 symbols), by Daniel Kirsch
    (https://detexify.kirelabs.org; code MIT, data ODbL). The first drawing loads its data (about 6 MB).
  - **File ▸ Export for arXiv…**: checks the project against arXiv's rules (engine, file names,
    figure formats, files outside the main folder, `.bbl` format, …), adds `00README.json` when arXiv
    needs it, strips comments, test-compiles the zip the way arXiv does, and only then saves it.
  - **File ▸ Download source (zip)…**: the project as it is, without build files or hidden folders.
- **New in alpha.6 to alpha.8**
  - **Several projects at once**: File ▸ New Window (⌘N), File ▸ New Tab (⌘T) or the **+** at the top
    right. The projects you had open come back at the next launch (hold ⌥ while launching to skip that).
  - **Several documents in one folder**, as on Overleaf: Recompile builds the open file when it is a
    document of its own (it has `\documentclass`), otherwise the main document.
  - **Files**: right-click a file in the tree for **Rename or move…** and **Move to Trash…**; references
    to the old name (`\input`, `\includegraphics`, …) are listed for you to update. Build files
    (`.aux`, `.log`, …) next to a `.tex` are hidden from the tree; Recompile ▾ ▸ **Clear build files**
    empties the app's own build folder (`.lo/build`), keeping the PDF.
  - **Sizes**: ⌘+ / ⌘− / ⌘0 make the whole window bigger or smaller (over the PDF they zoom the PDF
    instead). Settings ▸ General ▸ Interface size and Settings ▸ Editor ▸ Editor font size.
  - **PDF**: links in the PDF are clickable; the ⤓ button in the PDF toolbar saves a copy (**Download
    PDF**); a PDF opened from the file tree has its own zoom.
  - **Agents**: Settings ▸ Connections ▸ Agents (MCP) ▸ **Connect** sets up Claude Code, Codex or
    Gemini CLI (or shows what to paste for others). An agent's edits to an open file are shown for
    review (Accept / Revert, per change). Automatic sync never sends an agent's edit to Overleaf before
    you have accepted or reviewed it.
  - **Overleaf's TeX Live**: Settings ▸ Compile ▸ Overleaf's TeX Live; the Recompile menu tells you when
    this Mac's TeX Live differs.
- **New in alpha.1 to alpha.5**
  - **Overleaf sync**: open a project from Overleaf, bring coauthors' edits in, and send yours,
    automatically every few seconds if you want (see "Automatic sync with Overleaf" in section 4).
  - **Overleaf comments and review**: comments and suggestions beside the text, a new comment from a
    selection, reply/resolve/accept, and actions made offline are sent when you reconnect.
  - **History with Overleaf**: Overleaf's versions and labels next to your own, labels on any earlier
    version (also on Overleaf when the version matches exactly), compare with an Overleaf version.
  - **Writing**: Insert ▸ Table… and Figure…, Insert ▸ Characters from other scripts… (Osage, Chinese and
    more), Spanish and French spell check, word count that handles Chinese.
  - **App**: a Projects screen, Settings ▸ General ▸ Features to turn parts off, a terminal dock,
    and "Update library" for the Zotero mirror.
- **Projects and editing**
  - Open a folder, file tree, tabs, autosave, CodeMirror editor.
  - Overleaf-style keymap (⌘-b, ⌘-i, ⌘-/, ⌘-d, ⌘-Shift-l go to line).
  - Multi-cursor (⌘-⌥-Up / ⌘-⌥-Down, ⌘-⌥-Right / ⌘-⌥-Left for the next / previous
    occurrence) and column selection (Alt-drag).
  - LaTeX and `.bib` syntax highlighting, and section folding.
  - Autocomplete for commands, environments, packages, labels, files, citations and your own
    macros (⌘-Space or Ctrl-Space), and an Outline panel.
  - Math preview on hover.
  - Local spell check (suggest-only, en-US / en-GB) and an optional LanguageTool grammar check (off by default).
  - Find/replace (⌘-f) and project-wide search (⌘-Shift-f).
  - Word count (texcount) for the project and for a selection (⌘-Shift-c).
  - Paste a screenshot into a `.tex` file: it lands in `figures/` with an `\includegraphics` stub.
  - Figure freshness badges in the file tree.
  - Symbols panel: find a symbol by command, keyword or Unicode character, or draw it (recognized
    by Detexify).
  - Themes: six built-in themes (light and dark), a theme editor, VS Code theme import and a
    theme builder (from colors or an image). The theme picker is the gear at the bottom of the left rail.
- **Compile and PDF**
  - ⌘+Enter compiles with latexmk. ⌘+S saves, then compiles.
  - **Automatic engine choice.** A `% !TEX program = …` line in the first 20 lines of the main
    file wins; otherwise a compiler you picked; otherwise the preamble decides (for example
    `fontspec` → XeLaTeX, `luacode` → LuaLaTeX); otherwise pdfLaTeX. The Recompile menu shows the
    decision and why.
  - **Runaway compiles are stopped.** A log over 50 MB, a log growing over 20 MB in 10 s, or a run
    longer than the time limit (default 10 min; Recompile ▾ → "Stop compile after") stops the
    compile. The log keeps the first error, and the banner offers "Allow longer".
  - Log pane with plain-language hints and quick-fixes, plus Code Check for unclosed environments.
  - Checks panel (page limit, anonymization), File ▸ "Export for submission…" (zip plus a test
    compile) and File ▸ "Export for arXiv…" (see "New in alpha.9").
  - PDF viewer with zoom and fit, and an optional dark PDF display.
  - SyncTeX both ways: ⌘+⌥+J (source to PDF), double-click in the PDF (PDF to source),
    ⌘+⌥+Shift+J or the ← button (PDF reading position to source). PDF-to-source now lands
    on the right line at every zoom level and display scaling. The editor's file bar has a
    **→ Show in PDF** button.
  - A detachable PDF window for a second monitor. Its toolbar has → and ← sync buttons too.
- **History**
  - A central git repository keeps automatic snapshots of your project.
  - Timeline, labelled versions, diffs, restore a file or the whole project.
  - "Compare as PDF" (latexdiff) between two versions.
  - Optional remote (git URL or GitHub token) with a sync indicator and a conflict view.
- **Zotero**
  - Zotero panel: search, Cite, add to `.bib` without duplicates, `.bib` hygiene checks.
  - `\cite{` completion from your `.bib` and from Zotero.
  - A read-only mirror of your Zotero libraries (`library.bib`, refreshed about every minute
    while Zotero is running). When Zotero is closed, search and `\cite{` completion use it (the
    panel says "Search library mirror").
  - "Different details" notes when your `.bib` entry differs from Zotero's. Updates are
    suggest-only: one entry per click, only the fields you tick, citekeys never changed.
- **Agents (MCP)**
  - A small MCP server on `127.0.0.1` lets an agent (Claude Code, Codex, Gemini CLI, …) read the
    app's state, open files, compile or show a spot in the PDF. Through it an agent cannot edit your
    text or push; a citation it proposes is a suggestion you insert yourself (unless you allow it in
    the Agents settings). An agent run in the terminal edits files directly; open files then show its
    changes for review.
  - Set it up from Settings ▸ Connections ▸ Agents (MCP) ▸ **Connect**.
  - It is **on by default**. The first launch shows a one-time notice; **View ▸ Agent access (MCP)**
    or Settings ▸ Connections ▸ Agents (MCP) turns it off at any time. Each launch uses a new access token.
- **App log**
  - Errors, failed commands and error dialogs go to `~/Library/Logs/app.infiniteleaf.desktop/infiniteleaf.log`,
    with your home folder and project path redacted. Attaching it to a bug report helps.
- **Safety and storage**
  - Exact, atomic saves; a "changed on disk" banner instead of silent overwrites.
  - **Recovery of unsaved text.** Text the editor is holding (a failed save, or the "changed on
    disk" hold) is journaled to the app data folder. After a crash or force quit, the editor
    offers "Restore into editor" or "Discard".
  - One running copy of the app at a time; a second launch focuses the first window.
  - **Project settings and the word list now live in `.infiniteleaf/`** inside the project
    (`settings.json`, `words.txt`), so they are kept in History and carried by
    "Add to InfiniteLeaf". An older project's `.lo/settings.json` and `.lo/words.txt` are copied
    over once. `.lo/` keeps only build output and machine-local state.
  - A project in a cloud-synced folder (iCloud Drive, Google Drive, Dropbox, OneDrive) gets a
    notice, and the central History repository is refused there.

## 2. Before you start
**Required**
- **macOS 12 or later**, Apple Silicon or Intel, with its Safari updates installed (Safari 17.4 or
  newer). Pick the matching download:
  - Apple Silicon (M1 or later): `InfiniteLeaf-0.2.0-alpha.14-aarch64.dmg`.
  - Intel: `InfiniteLeaf-0.2.0-alpha.14-x86_64.dmg`, if this release has one.
  - Not sure? Apple menu ▸ About This Mac: "Chip: Apple M..." means Apple Silicon, "Processor: Intel..." means Intel.
- **MacTeX or BasicTeX**, with `latexmk` and `synctex`.
  - MacTeX installs into `/Library/TeX/texbin`, which the app finds even when launched from Finder.
  - BasicTeX is smaller but you must add packages yourself (`sudo tlmgr install latexmk <packages>`).
  - Check in Terminal: `latexmk -v` and `synctex help` should each print a version or usage text.
    If the app says "TeX not found", it names the missing tool.
- **git**, version 2.25 or newer (2.39.1 or newer recommended). Needed for History.
  - Check: `git --version`. If macOS offers to install the Command Line Tools, accept.
- **A GitHub account** only if you want to file a bug report as a GitHub issue (section 8). Downloading
  needs no account.

**Optional**
- **Zotero 7 or newer**: unlocks the citation panel and Zotero `\cite{` completion.
  - Zotero ▸ Settings ▸ Advanced: turn on "Allow other applications on this computer to communicate with Zotero".
  - Keep Zotero running while you write.
  - Check: the Zotero panel in InfiniteLeaf shows a connected status. Or, with Zotero open, `http://127.0.0.1:23119/api/users/0/items/top?limit=1` in a browser returns JSON (a 403 means the setting above is off).
  - If Zotero is closed, the panel says so; `.bib` keys still complete and search uses the library mirror.
- **Better BibTeX for Zotero**: stable citekeys and the Zotero picker (⌘-⌥-c).
  - Download the `.xpi` from the Better BibTeX releases page, then Zotero ▸ Tools ▸ Plugins ▸ "Install Plugin From File...", then restart Zotero.
  - Check: ⌘-⌥-c in a `.tex` file opens Zotero's picker. Without it, the shortcut focuses the panel search box.
- **latexdiff**: unlocks "Compare as PDF" between two versions in History.
  - Check: `latexdiff --version`. It ships with MacTeX. With BasicTeX: `sudo tlmgr install latexdiff`.
- **texcount**: exact word counts.
  - Check: `texcount -v`. It ships with MacTeX. Without it you get an approximate count labelled "approx.".
- **A LanguageTool server**: grammar checking, local only. Turn it on from the Spelling menu in
  the status bar ("Grammar (LanguageTool)").
  - Start: `java -cp languagetool-server.jar org.languagetool.server.HTTPServer --port 8081` (needs Java).
  - Check: `curl http://localhost:8081/v2/languages` returns JSON. Only a loopback address is accepted.

## 3. Installing
1. Open `InfiniteLeaf-0.2.0-alpha.14-<arch>.dmg` and drag **InfiniteLeaf** to **Applications**.
2. The app is not signed with an Apple Developer ID (it carries only an ad-hoc signature), so
   macOS blocks a normal double-click the first time. You only need to get past this once:
   - **macOS 14 and earlier:** right-click (or Control-click) the app ▸ **Open**, then **Open**
     again in the dialog.
   - **macOS 15 (Sequoia) and later:** the right-click route no longer offers Open. Double-click
     the app once and close the warning, then open System Settings ▸ Privacy & Security, scroll
     to the message about InfiniteLeaf and click **Open Anyway**. Confirm with your password.
3. **Fallback:** if macOS says the app is "damaged" or still "can't be opened", clear the
   quarantine flag in Terminal, then open it again:
   ```
   xattr -dr com.apple.quarantine /Applications/InfiniteLeaf.app
   ```
4. There is no auto-update in the alpha. To update, download the next release and replace the app.

## 4. First run
1. **Use a COPY of a paper, not your only copy.** This is an alpha. Copy the project folder
   somewhere new and open that.
2. Choose "Open folder". The file tree appears and the main `.tex` file is detected.
3. **Compile** with ⌘+Enter. The PDF appears on the right. The error and warning counts are on the Recompile button; **View ▸ Compile log** shows them.
4. **Try SyncTeX.** Put the cursor on a line and press ⌘+⌥+J. Then double-click a word in the PDF.
   - If you copied a folder that already had a `.lo/build`, compile once first. Otherwise sync says "outside the project".
5. **History (optional).** On first launch a setup dialog offers a central folder for snapshots.
   - Accept the suggested location or choose your own. "Not now" is fine; you can set it up later.
   - Avoid cloud-synced folders (iCloud Drive, Google Drive, Dropbox, OneDrive) for the central
     folder; the app refuses them. Two machines syncing a git repository underneath git can corrupt it.
   - Then use "Add to InfiniteLeaf" on your project copy. The original folder is left untouched.
6. If you want, set a page limit or main file in `.infiniteleaf/settings.json` (see section 7), then reopen the project.

### Automatic sync with Overleaf every few seconds
Set this up once per project. Both directions are off until you turn them on.
1. **Link the project.** Projects screen ▸ **Open from Overleaf…** (token, history folder, project address).
2. **Allow pushing.** New links never push. Click the sync button in the top bar (it shows the state,
   for example "● synced") to open the sync panel, then **Allow pushing**.
3. **Choose how often.** In the same panel, **Sync with Overleaf every**: 1 second to 5 minutes
   (default 5 minutes). Short intervals apply only while the InfiniteLeaf window is in front; in the
   background it checks once a minute. Below 15 seconds Overleaf may ask the app to slow down, and the
   panel then says "Overleaf asked us to slow down · next try …".
4. **Bring coauthors' edits in.** Tick **Apply Overleaf changes automatically**.
5. **Send your edits out.** Tick **Send my edits to Overleaf automatically**, then choose **Send my edits
   every**: 5 s, 15 s, 30 s, or 1 to 15 min (default 5 min). Short settings feel as live as Overleaf
   but add more entries to Overleaf's history. Your edits also go right away when you compile, close the
   project or quit. The app always takes Overleaf's latest changes first, merges, then sends.
6. **What waits for you.** Renaming or moving a file, reformatting a whole file, rewriting more than
   30 % of a file at once, and deleting a file on Overleaf are not sent automatically. The panel says
   "needs a look"; press **Review and push** for those. Everything else goes out on its own, as it would
   in Overleaf's editor. Only adding text (for example new `.bib` entries) is never held, however big.
7. **Offline.** Edits wait and go out, after a merge, once you are back online.
8. **While you type.** A coauthor's change to the file you have open merges into your text as you work,
   with no prompt (one ⌘Z removes it). If you both changed the same lines, a card at that place offers
   **Use mine / Use theirs / Keep both**. Choosing yours over theirs holds that file for your review
   before anything is sent, so a coauthor's text is never undone on Overleaf without you seeing it.

The panel's header shows "Live · every N s" while this is on. Comments in the margin are separate:
Settings ▸ Connections ▸ Overleaf. Linking a project, syncing by hand and comments, step by step:
[Overleaf guide](https://github.com/rodelcr/infiniteleaf-alpha/blob/main/OVERLEAF.md). Zotero:
[Zotero guide](https://github.com/rodelcr/infiniteleaf-alpha/blob/main/ZOTERO.md).

### Overleaf comments: view, reply, resolve, accept
For a project linked to Overleaf. Off until you turn it on.
1. **Turn it on.** Settings ▸ Connections ▸ Overleaf: tick **Show Overleaf comments and suggestions**
   to see them. To act on them too, also tick **Allow accepting, rejecting, resolving and replying on
   Overleaf from InfiniteLeaf**. Both are marked unofficial: they use Overleaf's website, not its Git
   bridge, and may stop working when Overleaf changes its site.
2. **Sign in to overleaf.com once**, in the app's own window: Settings ▸ Connections ▸ Overleaf ▸
   **Browse Overleaf…**. If you are not signed in, the margin says so and offers **Open Overleaf
   review**; sign in there, then press **Check now**.
3. **See the comments.** Click **Review**. It is in the file bar above the editor, on the right, and
   always stays there (in a narrow window the file name shortens instead). **Review** on the left rail
   opens the same margin on its Overview tab. Until step 1 is done, or in a project not linked to Overleaf, both are greyed out:
   click one and it says what is missing, with a button that takes you there.
   A margin opens beside the text: **Current file** shows each comment level with the text it is on;
   **Overview** lists every file's comments and suggestions (click one to jump there). **Check now**
   reads Overleaf again; otherwise it refreshes with the sync interval.
4. **Reply and resolve.** Click a comment's card: type in **Reply** (Enter sends, Shift+Enter is a new
   line) or press **Resolve**. Resolved comments are under **Resolved (N)** at the bottom, with **Reopen**.
   **Edit or delete your own:** a message's **⋯** menu has **Edit** (Save / Cancel; ⌘Enter saves, Esc
   cancels) and **Delete**. Delete on the first message of a thread you started removes the whole
   thread, after you confirm, as on Overleaf; resolved threads you started can be deleted from
   **Resolved (N)**. Other people's messages cannot be edited or deleted from InfiniteLeaf.
5. **Suggestions (tracked changes).** Each one has **Accept** and **Reject**; a group has
   **Accept all** / **Reject all**. A reject finishes with your next push.
6. **New comment.** Select text in a `.tex` file: an **Add comment** button appears above it. Type the
   comment and press **Comment**.
7. **Suggesting (track changes).** The **Editing ▾ / Reviewing ▾** switch in the file bar turns
   Overleaf's track changes on or off for you, as in Overleaf: in **Reviewing**, the edits you send to
   Overleaf arrive there as suggestions your coauthors accept or reject. The switch works only when **both** switches in step 1
   are on **and** the project may push (sync panel ▸ **Allow pushing**; new links start read-only), and
   you are signed in. Otherwise it is greyed out; click it to see what is missing and go fix it.
   Pushing in **Reviewing** needs that overleaf.com sign-in too (Overleaf has to turn track changes on
   first); if it has lapsed, the push stops and offers **Sign in to Overleaf…**, then press Push again.
8. **Offline.** Actions you take offline wait ("Queued — sent when Overleaf answers") and go out when
   Overleaf answers again.

## 5. Please try
Each item: action, then what you should see. Tell us if anything differs.
1. **Compile.** Open a copy of your paper, press ⌘+Enter. The PDF appears; the Recompile button shows the error and warning counts, and the first row of its ▾ menu shows the page count.
2. **Error markers.** Add `\foo` on an empty line and compile. Only `\foo` is underlined and has a gutter marker; Logs ▸ Errors shows "Undefined control sequence" with a hint. Removing it and recompiling clears the marker.
3. **Click a log entry.** Clicking `main.tex:<line>` in Logs opens that file at that line.
4. **Code Check.** Type `\begin{equation}` with no `\end`. It is flagged before compiling; the quick-fix inserts only `\end{equation}`, and Cmd+Z undoes it in one step.
5. **Forward SyncTeX.** Open a file, put the cursor on a line, press ⌘+⌥+J. The PDF scrolls to it and a yellow box fades over about 2 s.
6. **Inverse SyncTeX.** Double-click a paragraph in the PDF. The editor opens the right source file at that line.
7. **Zoom.** Use the toolbar -/+, the percent menu (Fit page, Fit width), ⌘+= / ⌘+- / ⌘+0 over the PDF, or pinch. Pages stay sharp after you stop, and your place is kept after a recompile.
8. **Detached PDF window.** Click Detach. A PDF window opens and the editor takes the full width. Recompile: the window reloads and keeps its page. Quit and relaunch: the window comes back at the same size and position (the app starts attached).
9. **Export for submission.** File ▸ "Export for submission…". The report shows a successful test compile and the page count. An undefined `\cite` key makes the export refuse and list the key.
10. **Paste a screenshot.** Copy a screenshot, paste on an empty line in a `.tex` file. `figures/pasted-<date-time>.png` is created and an `\includegraphics` line is inserted.
11. **Find and project search.** ⌘-f with a regex such as `a(\d)` replaced by `b$1`; ⌘-Shift-f for project-wide search. Clicking a hit selects the exact match.
12. **Word count.** Select a paragraph, press ⌘-Shift-c. A tooltip shows the printed-word count.
13. **History.** After "Add to InfiniteLeaf", edit and wait about 3 minutes for an `autosave` entry. Label a version "Draft 1", click it to see the diff, restore one file (confirm dialog; open tabs reload).
14. **Quit with unsaved edits.** Type something and press Cmd+Q right away. Nothing is lost; with a detached PDF window, both windows close.
15. **Zotero.** With Zotero running and the API enabled, type `\cite{` plus a few letters. Your `.bib` keys appear first, then Zotero items. Picking one appends exactly one entry to the `.bib`; the diff is only added lines at the end. Recompile: no undefined citations.
16. **Themes.** Open the theme picker, edit a theme, change a color. The live preview updates; Cancel restores your theme. PDF pages are never recolored.
17. **Engine choice.** In a copy of a paper that uses `fontspec`, compile without a `% !TEX program` line. The Recompile menu says XeLaTeX was chosen from the preamble.
18. **Symbols.** Open the Symbols panel from the left rail, draw an integral sign or search "alpha", and insert it. The first drawing takes a moment while Detexify's data loads; the credit line under the drawing area links to Detexify.
19. **MCP switch.** On first launch a one-time notice explains the MCP server. Turn it off with **View ▸ Agent access (MCP)**, then on again.
20. **Export for arXiv.** On a copy of a paper: File ▸ "Export for arXiv…". It either says "Ready for arXiv" (with any warnings) and saves a zip, or "Not ready for arXiv" with what to fix and no zip. Unzip it: no `.lo`, no comments, the `.bbl` beside the main file.
21. **Several projects.** File ▸ New Window (⌘N) and File ▸ New Tab (⌘T): open a second project in each. Quit and relaunch: both come back.
22. **Download PDF.** Click ⤓ in the PDF toolbar. A save dialog in Downloads offers a copy named after the project.
23. **Interface size.** With the pointer over the editor or the top bar, press ⌘+ and ⌘−: everything grows and shrinks; ⌘0 resets. Over the PDF the same keys zoom the PDF only.
24. **Comments.** In a linked scratch project with comments on Overleaf, turn on both comment switches, open **Review**, reply to a comment and resolve another. Both show on Overleaf within a sync interval. Select a sentence ▸ **Add comment**: the comment appears on Overleaf.
25. **Mendeley library file.** Export your Mendeley library as BibTeX, choose it in Settings ▸ Connections ▸ Mendeley. The card shows the entry count (and any skipped). With Zotero closed, search an author in the Zotero panel and **Cite** a "Library file" hit: the key is Mendeley's and the project's `.bib` only grows at the end.
26. **Greyed-out Review.** With comments off (Settings ▸ Connections ▸ Overleaf), Review in the file bar and on the rail is greyed; clicking it explains why and its button opens the right settings.
27. **Edit a comment.** In a linked scratch project with both comment switches on, ⋯ ▸ Edit one of your comments, ⌘Enter: the new text shows on Overleaf too.
28. **Tab.** Tab at the start of a line indents 4 spaces; select three lines and press Tab, then Shift+Tab; type `\sec`, press Ctrl+Space, then Tab accepts the completion.
29. **Mendeley.** Settings ▸ Connections ▸ Mendeley ▸ **Connect**, sign in in the browser. Within a minute the card shows your reference count; `\cite{` plus an author's name lists them under **Mendeley**.
30. **Coauthor edits while you type.** In a linked scratch project with automatic apply on, keep typing in one paragraph while a coauthor (or you, in a browser tab) edits another paragraph on Overleaf. Their change appears without any prompt; one ⌘Z removes it. Then both edit the same line and try the three card buttons.
31. **Send my edits every.** Set it to 1 minute and type in two places a few seconds apart: one push about a minute later ("Next send about HH:MM" in the sync panel).
32. **PDF double-click near the end.** Double-click a line near the end of the PDF: the editor jumps there and the top bar stays in place.
33. **Tabs after a quit.** Open two projects, Window ▸ Merge All Windows, quit, relaunch: one window with two tabs, the same tab in front.
34. **Reveal in Finder.** Right-click a file in the file tree ▸ **Reveal in Finder**: Finder opens with it selected.
35. **Expired sign-in.** In Browse Overleaf, sign out of overleaf.com. Within a minute the sync button and panel say the sign-in has expired; sign in again and the line goes away.
36. **Dark theme cursor.** Pick a dark theme from the gear at the bottom of the sidebar, click in the text: the cursor is clearly visible.
37. **Closing the theme list.** Open it from the gear, then press Escape; open it again and click in the editor; open it again and press its ×. Each time it closes.
38. **The PDF shows on an older macOS.** On macOS 12-15, compile a short document: the PDF appears in the right pane.
39. **Dock icon size.** With InfiniteLeaf open, its Dock icon is the same size as the apps next to it.

## 6. Known gaps and limitations
**Not in this alpha**
- No auto-update (download releases by hand).
- macOS only. No Windows or Linux builds.
- No Developer ID signature or notarization (ad-hoc signature only).
- "Report a bug…" is in the Help menu, on the bug icon in the left rail, and on the Projects screen.

**Rough edges we already know about**
- Nothing in this build has been clicked through by a person on the final binary. The automated tests pass; the click-through is what you are doing now.
- A project copied with its `.lo/build` folder gives "outside the project" on PDF-to-source sync until you recompile.
- Settings in `.infiniteleaf/settings.json` are read when a project opens; after editing the file on disk, reopen the project. A corrupt or newer-version settings file is set aside as `settings.corrupt-<ms>.json` / `settings.newer-<ms>.json` with a notice, not overwritten.
- The central repository ignores some build-leftover patterns (`*.log`, `*.out`, `*.aux`, `*.toc`...) at every depth, and a project's own `.gitignore` is honoured. A data file named `chain.out` or a `*.pdf` ignore rule would be left out of history. The History panel lists open files that are ignored.
- Opening a folder that is already a git repository adds `.lo/` and `.infiniteleaf/` to its `.git/info/exclude` (its tracked `.gitignore` is not changed). Still, do not open an Overleaf git-bridge clone or a collaborator's repository directly.
- Custom themes, dictionaries, taught symbols and preferences stay on this machine; there is no export.
- Closing the app when files changed on disk or a sync is pending can take a few seconds.
- When history, sync or another program rewrites a file you are editing, InfiniteLeaf now merges it into your text (see "New in alpha.11"). The old "changed on disk" banner remains only where a merge is not possible: files over 2 MB, unreadable files, and text with git conflict markers. Its keep button now reads "Keep mine (undo their change)". The text you were holding is kept for recovery until you choose.
- A file with thousands of unclosed `{` switches the editor to basic highlighting ("Large or unusual file: using basic highlighting").
- Detached PDF window: the app starts attached; a "no match" toast can cover the file bar for up to 4 s.
- Export for arXiv checks against arXiv's published rules and test-compiles with your TeX Live, not arXiv's; always look at the PDF arXiv makes before announcing. Nothing is uploaded by the app.
- Mendeley: your own library only (not group libraries). Right after a first Connect, Mendeley may take a minute to accept the sign-in; the card says so and InfiniteLeaf retries by itself.
- "Compare as PDF" and remote sync need git, latexdiff and a working network or reachable remote as appropriate.

## 7. Your data
- **Saves are exact and atomic.** What you see in the editor is written byte for byte; InfiniteLeaf never reformats your files. A save writes a temp file and renames it into place.
- **Where things live**
  - Your project: the folder you opened, unchanged apart from two hidden folders:
    - `.infiniteleaf/`: project settings (`settings.json`: main file, compiler, page limit,
      anonymous mode, spelling) and the word list (`words.txt`). Kept in History.
    - `.lo/`: build output (`.lo/build/`), figure sources and other machine-local state. Not kept in History.
  - History: a central git repository in the folder you chose in the setup dialog (the suggested one is `InfiniteLeaf` in your home folder). It holds a copy of each project you add, with its history. Your original folder is not modified by "Add to InfiniteLeaf".
  - App settings, themes, dictionaries, symbols, recent projects, recovered unsaved text, the
    Zotero mirror and the MCP session file (`mcp/session.json`, readable only by you, new each
    launch): `~/Library/Application Support/app.infiniteleaf.desktop/` (see section 9).
  - The app log: `~/Library/Logs/app.infiniteleaf.desktop/` (paths redacted; 5 MB × 3 files).
  - A GitHub token or an Overleaf Git token, if you connect one, is stored in the macOS Keychain (service `infiniteleaf`), never in a file.
  - Display preferences (theme choice, layout, PDF zoom) are in the app's web storage on this Mac.
- **Nothing leaves your machine** except a bug report you choose to submit, calls to a remote you set up yourself, and, for a project you link to Overleaf, its sync with Overleaf (and its comments, if you turn them on). Zotero and LanguageTool are reached only on the loopback address, and the MCP server listens only on `127.0.0.1` (turn it off with View ▸ Agent access (MCP)). There is **no telemetry** and no update check.
- Still: it is an alpha. Work on a copy.

## 8. Reporting bugs
- Click the **bug icon** at the bottom of the left rail, or "Report a bug…" on the Projects screen or in the Help menu.
- A dialog shows a **preview of exactly what will be sent**:
  - app version, macOS version and chip, and the versions of latexmk, pdflatex, xelatex, lualatex, synctex, texcount and git (versions only, no paths);
  - your summary and description.
  - Paths are redacted: your home folder shows as `~`, the project root as relative, user names as `<user>`.
  - Two boxes are **off by default** because they can reveal paper content: the tail of the compile log, and the open file's name. Tick them only if you are comfortable.
- "Open GitHub issue" launches a **prefilled issue on the public `infiniteleaf-alpha` repository** in your browser. Nothing is sent until you press Submit there, and a submitted issue is **public**. "Copy report" puts the Markdown on your clipboard instead (send it to Rodrigo directly if you prefer).
- You need a **GitHub account** to submit an issue (the dialog names the exact repository).
- Long reports (over about 7,500 bytes) are truncated in the URL: the full report is copied to your clipboard first, then the browser opens. Paste it into the issue.

## 9. Uninstalling
Quit the app, then:
1. Delete `/Applications/InfiniteLeaf.app`.
2. App data (all optional; delete to reset):
   - `~/Library/Application Support/app.infiniteleaf.desktop/`. On macOS the app's config and
     data folders are the same folder. It holds `central.json`, `recents.json`, `themes/`,
     `pdf-window.json`, `agent-policy.json`, `dictionaries/`, `symbols/`, `zotero/` (the mirror),
     `mcp/` and `recovery/` (recovered unsaved text).
   - App log: `~/Library/Logs/app.infiniteleaf.desktop/`.
   - Web storage (theme, layout, zoom): most likely `~/Library/WebKit/app.infiniteleaf.desktop/`. Not yet confirmed on a release build.
3. Keychain: if you connected GitHub or Overleaf, open Keychain Access and delete the entries with service `infiniteleaf`.
4. Your history: the central repository folder you chose (suggested name `InfiniteLeaf` in your home folder) is **not** removed automatically. Delete it only if you do not want the history.
5. Inside each project you opened: the hidden `.lo/` folder can be deleted; it only holds build output and machine-local state. `.infiniteleaf/` holds the project's settings and word list; delete it only if you want those gone.
