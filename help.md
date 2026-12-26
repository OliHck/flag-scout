# Flag Scout Tool – Help

Help for Flag Scout Tool (https://olihck.github.io/flag-scout/): draw, catalog and analyze 5-on-5 flag football plays in your browser – no account, your plays stay on your device. The quick start shows the essentials for each tab; the details below cover everything – search them with the field at the top.

## Quick start {#quick-start}

### Plays {#qs-plays}
1. Narrow the plays with **Team**, **Field** and **Formation**; **More filters ▸** has the rest (concept, depth, opponent, event, target, down, search). **Set as focus** saves them as the [start filters](#focus).
2. Tap a card to open the play; **‹ ›** or a swipe step to the next one.
3. **PDF export** prints the filtered plays. For your own choice: **Select**, tap plays, then **PDF**.
4. Tap ☆ to mark a must-know play. Old plays: **Archive** (play details or selection) – nothing is deleted.

More: [Plays](#catalog) · [Play details](#play) · [Select](#select) · [Archive](#archive)

### Analysis {#qs-analysis}
1. The heatmap shows **where the routes end** for the filtered plays – Open Field or Endzone.
2. **Options ▸ → Count:** “By frequency” or “Targets only” use the game log. **Receiver:** only the routes of X, Z …
3. Open **Concepts & depth** and tap a bar to filter by it.
4. Only some plays: in the Plays tab **Select** them, then **Analyze**.

More: [Heatmap](#heatmap) · [Receiver](#receiver) · [Selection](#analysis-scope)

### Drafts {#qs-drafts}
1. New plays wait here – from Draw or from Import.
2. Check the graphic and the fields; tap **OK** on unsure values.
3. **Approve** puts the play into the catalog (**Approve all** for many). “Same as” and “Variant of” mean the play is already in the catalog.

More: [Drafts](#drafts) · [Duplicates and variants](#duplicates)

### Draw {#qs-draw}
1. Set field and **formation** at the top (tap the formation again or **⇄ Flip** for the other side); team and season are in the **Save** box.
2. Tool **Route**: draw from a player. **Option**, **Delay**, **Motion** and **Ball** for the rest; tap a player to change label or colour.
3. Pick the concept, then **Save & next** – the play goes to Drafts, the field is ready for the next one.
4. Drawing from a game video: **Video** (top right above the field, on a phone the ▶ icon next to Clear) shows a YouTube video above the field.

More: [Draw](#draw) · [Tools](#draw-tools) · [Video](#draw-video)

### Export, import, backup {#qs-export}
1. **Back up regularly:** Export ▾ → **Backup & restore** → **Back up now** (all plays with game log and must-know marks). Your plays exist only in this browser.
2. On a new device: **Backup & restore → Restore** brings everything back with the same IDs. **Import** is for plays someone sent you.
3. Add the tool to your **home screen** – it works like an app and starts offline. iPhone/iPad: the app has its own storage, so back up in Safari and restore in the app.
4. Keep teams or seasons apart in **catalogs**: **Catalog: … ▾** at the top. Backups always cover the open catalog.

More: [Export and import](#export) · [Backup and restore](#backup) · [Your data](#storage) · [Catalogs](#catalogs) · [Use it as an app](#app)

## Getting started {#start}

### The page at a glance {#tabs}
- **Header:** the number of plays and teams, **PDF export**, the menu **Export ▾** (with [Backup & restore](#backup)), **Import**, [Teams](#teams) and **?** (this help). On a phone these sit in the menu **⋯** next to the title.
- **Tabs:** the tab row stays at the top while you scroll. If there are more tabs than fit, the edge fades and a small arrow **‹ ›** shows – tap it or swipe the row. Switching tabs further down the page keeps the tab row where it is.
- **Back and forward** of the browser (also the mouse side buttons and Android’s back button) go to the previous tab and close an open play, the help or a dialog. Forward opens the tab or play again. While you edit a play, the first Back only warns – go back again to discard the changes.
- **Plays:** all plays as cards, with filters. Tap a card to open the [play details](#play).
- **Analysis:** the [heatmap](#heatmap) of route ends for the filtered plays.
- **Drafts:** new plays wait here until you approve them – see [Drafts](#drafts).
- **Draw:** draw plays with pen, finger or mouse – see [Draw](#draw).
- The filters at the top work for **Plays** and **Analysis** together.

### First start {#first-start}
- With no plays yet, **Plays** shows **Draw your first play**, **Import a file** and **Load example plays**. **Restore a backup** brings back the plays from another device – see [Backup and restore](#backup).
- **Load example plays** adds four example plays (team “Demo”) to try the catalog, the analysis and the PDF. **Remove examples** above the cards deletes them again.
- Drawn and imported plays wait in [Drafts](#drafts) first. Until you approve them, Plays shows how many are waiting and **Review drafts**.
- Sort, the view button and **Show targets** appear once there is a play.

### Your data stays in this browser {#storage}
- Your plays are saved **only in this browser on this device**. Nothing is uploaded, there is no account.
- Another browser, another device or a private window does not see them. Clearing the browser data deletes them.
- So **back up regularly**: Export ▾ → Backup & restore → Back up now – see [Backup and restore](#backup). On a computer with Chrome or Edge the tool can also [save to a folder](#folder) by itself.
- At the start the tool asks the browser for **persistent storage**. Backup & restore shows the answer: *persistent* means the browser does not clear your plays on its own; otherwise it may clear them when space runs low.
- iPhone and iPad keep data most reliably in the [app on the Home Screen](#app).
- The backup is how you [move your plays to another device](#move); to share plays with others use [JSON](#json).

### Use it as an app {#app}
- **iPhone / iPad:** open the page in Safari → Share → **Add to Home Screen**.
- **Android:** open the page in Chrome → menu ⋮ → **Add to Home screen** / **Install app**.
- **Computer:** Chrome or Edge show an install icon in the address bar.
- The app starts **without internet**, too. Started online, it opens the newest version. Was it still open in the background, the [update bar](#updates) appears instead – tap it.

### iPhone and iPad: separate storage {#iphone}
- On iPhone and iPad the app on the Home Screen has **its own storage**, separate from Safari – plays you saved in Safari are not in the app.
- Before you switch: in Safari choose Export ▾ → **Backup & restore → Back up now**, open the app and choose **Backup & restore → Restore from backup** with that file. Plays keep their IDs, game log and must-know marks. From then on use only the app.

### Catalogs {#catalogs}
- A **catalog** is a separate collection of plays, e.g. one for your club and one for a national team. Each catalog has its own plays, drafts, game log, must-know marks and backups.
- The open catalog is shown at the top: **Catalog: <name> ▾**. Pick another one in this menu – the page reloads with it. Unsaved work (a drawing in Draw, an open edit) asks first. Next time the tool opens the catalog you used last.
- **New catalog…** starts an empty catalog and switches to it. **Rename…** renames the open catalog. A name must not be empty or the same as another catalog (upper and lower case count as the same).
- **Delete…** deletes the open catalog with all its plays, drafts and game log. It shows how many there are and asks you to type the name. The last catalog cannot be deleted. Back up first if you might need the plays again.
- Your plays from before there were catalogs are in **My plays**.
- **Backups per catalog:** Back up now, Restore from backup and [Save to folder](#folder) always work on the open catalog. File names start with the catalog name (e.g. *playbook-club-export-….json*), and the file notes the catalog. Restore and Import put the plays into the open catalog – switch first.

### Move plays to another catalog {#catalog-move}
- Only shown when there are at least two catalogs.
- **A whole team:** Teams → **Move to… ▾** next to the team → choose the catalog.
- **Any plays, also from several teams:** **Select**, pick the plays → **Move to catalog (n)** → choose the catalog.
- It asks first, e.g. “Move 22 plays (Team A) to “Club”? 3 get new IDs.”
- Game log and must-know marks move along. Drafts stay in this catalog, and so do the opponents named in other plays.
- If a play ID is already taken in the other catalog, the play gets the next free number of its team. The old ID is noted in the play (JSON → *_meta*).
- Moving is safe: the plays are first copied and checked, then removed here. If it stops halfway, nothing is lost – some plays may then be in both catalogs; delete the extra ones.
- **Open “…”** in the dialog switches to the other catalog.

### Updates {#updates}
- When a newer version of the page is out, a bar at the top says **Update available – tap to reload**. Tap it to load the new version, or tap **✕** to hide it until the next start.
- The page checks when you come back to it (switching apps or tabs). An open page never reloads by itself; opened anew, it starts with the newest version.
- Unsaved work (a drawing in Draw, an open edit, a draft field you are typing in) is protected: the first tap only warns, tap again to reload anyway.
- Bar still there after reloading? Close the page and open it again.

### Fold-out areas {#folding}
- Extra options fold out where you need them: **More filters ▸** (plays and analysis), **Options ▸** (heatmap), and in a play **Game log** and **JSON**. Each remembers in this browser whether it is open.
- Folded filters and options still work – they are listed as chips (“Also filtered”, “Options”); tap × to remove one.
- **ⓘ** next to a text shows more background; tap it again to hide it.

## Plays {#catalog}

### Cards and sorting {#cards}
- Each card shows the play's graphic, its ID and the ★ for [must-know](#must-know) (tapping just next to the star also counts). Formation, concept, depth and comment are in the [play details](#play).
- The play ID is built from team, formation, Endzone and a number, e.g. `TIGE_Spread_03` or `TIGE_Pro_EZ_01` (team “Tigers”). It changes when the formation or the field changes.
- **Sort:** by name, by formation, by date (newest or oldest saved first) or by **Frequency** (most uses in the [game log](#game-log) first – the Opponent and Down filters count; same number → by ID). Open Field plays always come first, then Endzone plays, grouped by distance: 10 yd / 2PAT, 5–10 yd, 5 yd / 1PAT. With Frequency there are no distance groups – all Endzone plays are sorted by uses.
- PDF and ‹ › in the play details follow the same order.
- **Compact view** (the grid button next to Sort): smaller cards – two per row on a phone, five or more on a computer, using the full window width. Long play IDs are shortened with “…”; the browser remembers your choice. Tap it again for the large cards. Selecting, Show targets work the same, the PDF does not change.
- **Show targets** shows the targets on every card (off by default). The number of uses from the [game log](#game-log) always stands next to the ★, e.g. “×7”.

### Filters {#catalog-filters}
- Always visible: **Team**, **Field** (switch **All · Open Field · Endzone**, with the number of plays), **Formation** and the ☆ for must-know plays only.
- **More filters ▸**: Direction, Concept, Depth ([profile](#depth-profile) or combination, e.g. 2-1-1), Season, Opponent, Event, Target, Down, Field pos. and Search (play ID, comment, concept, opponent, event). Folded, the button shows how many of them are set.
- Every list only offers values that exist with the other filters, with the number of plays, e.g. “Flood (3)”.
- **Several values per filter** (all filters except Field): tap a filter to open its list and tick as many values as you like – e.g. Formation Trips and 4-Bunch, or two opponents. The list stays open; tap next to it or press Esc to close.
  - Plays need to match **one** of the ticked values of a filter and **all** filters, e.g. “Trips or 4-Bunch, and season 2026”.
  - **All** at the top removes all ticks – nothing ticked means all values. To pick just one value, tap All and then the value. With a mouse, **Only** at the end of a row (shown when you point at it) keeps just this value.
  - The closed filter shows what is ticked (“Trips, Wing”, from three values “3 formations”); the small **×** next to it clears the filter without opening it.
  - Depth: the profile row (“Vertical (all)”) ticks all its combinations; with only some of them ticked it shows a half tick.
  - Keyboard: arrow keys move, Space ticks, Enter keeps only this value, Esc closes.
- **Show archived** (in More filters) shows [archived plays](#archive) greyed out with the badge “Archived”.
- **Clear filters** resets all filters, including Show archived – with a [focus](#focus) it is called **Reset to focus** and goes back to the focus. Filters also apply to the [heatmap](#heatmap), the PDF and the exports.
- **Field** is one switch for Plays and Analysis – a field you pick in one tab also applies in the other. The Analysis always shows one field, so **All** is greyed out there: with All it picks one itself, marked with * (explained below the heatmap), and the filter stays All, so the Plays tab still shows all plays. A Depth combination that does not exist in the new field is removed.
- Opponent, Event, Target, Down and Field pos. ([field position](#field-position)) come from the [game log](#game-log) and the play itself ([events](#events)).

### Focus {#focus}
- A focus is a saved set of filters, e.g. the current season and tournament – also with several values, e.g. two teams. The page always starts with it, in Plays and Analysis.
- Set the filters and tap **Set as focus** (in the focus row under the filters). Search, must-know and Show archived are never part of it. **Remove focus** (small, at the right of that row) deletes it.
- The chip **Focus: …** shows it. Tap it to turn the focus off and see all plays; tap again to turn it back on. Filters you set yourself stay. Off stays off on this device, even after reloading.
- **Reset to focus** goes back to the focus. The counts on Reset to focus and More filters only count what differs from the focus.
- With More filters closed, the line above the cards shows the focus too, e.g. “200 of 226 plays · Focus: 2026 · @ WC2026”.
- Plays without the value (e.g. without a season) are left out, like with any filter.

### Must-know {#must-know}
- Tap ☆ on a card or next to the play ID in the play details to mark a play every player has to know. Tap again to remove it.
- Everyone sees the ★. The ☆ filter next to Formation shows only must-know plays; the PDF notes it in its filter line.
- The mark belongs to the play ID – if the ID changes (new formation), the mark is lost.
- The marks are part of the JSON export and the [backup](#backup): Restore brings them back, [Import](#import) puts them on the new IDs.

### Teams {#teams}
- **Teams** in the header (on a phone in the menu **⋯**): **Hide** / **Show** a team or **Delete** all its plays (you confirm by typing the team name).
- Each team shows its **code** – the start of its play IDs, e.g. `ABC` in `ABC_Spread_03`. **Code** changes it: 2–6 capital letters or digits, not used by another team.
- If plays already use the old code, you choose: **Rename play IDs too** (only the code at the start changes, e.g. `ABC_Spread_03` → `AB_Spread_03`; game log, must-know marks, Undo last edit and drafts move along) or **Only change the team code** (existing IDs stay, new plays get the new code). If a new ID already exists, nothing is renamed and the IDs are listed.
- **+ New team** adds a team with name and code before it has plays – choose it in [Draw](#draw) or when you edit plays.
- Hidden teams are left out of the catalog, the heatmap and the PDF. “Show hidden teams” shows them again (marked “hidden”). The JSON export and the backup always contain all teams.
- Backups: the dialog links to [Backup & restore](#backup).

### Opponents {#opponents}
- **Teams → Opponents** lists every name that only appears as an opponent (no plays of its own), with the number of plays and uses.
- **Rename** fixes a name everywhere – in the plays, the [game log](#game-log) and the drafts. Renaming to a name that already exists (upper/lower case does not matter) merges both.
- **Delete** removes the name from all plays and drafts. The uses stay in the game log, with unknown opponent.

### Events {#events-manage}
- **Teams → Events** lists every [event](#events) of plays and uses, with the number of plays and uses.
- **Rename** fixes a name everywhere – in the plays, the [game log](#game-log) and the drafts. Renaming to a name that already exists (upper/lower case does not matter) merges both.
- **Delete** removes the name from all plays and drafts. The uses stay in the game log, with unknown event.

### Select plays {#select}
- **Select** turns on selection mode: a click on a card adds or removes it (Ctrl/Cmd + click works too), Shift + click adds the range from the last clicked play.
- The bar at the bottom: **Select all** (all filtered plays, never [archived](#archive) ones), **Deselect filtered**, **Only selection** (only the selected plays, in the order you picked them), **Clear**, **Done**. On a phone the bar is one line – **n selected · PDF · Actions ▾ · Done** – and everything else is under **Actions ▾**.
- **PDF** prints the selection in the order you picked it – handy for a training sheet across teams.
- **Analyze** opens the [Analysis](#analysis-scope) with only the selected plays.
- **JSON** exports only the selected plays. **★**, **Edit**, **Archive** and **Delete** work on all selected plays.
- The selection stays when you change filters or sorting, and is gone after reloading the page.

### Edit several plays {#bulk-edit}
- **Edit** in the selection bar: set or clear the **season**, **add** or **replace opponents** or **events** (pick them as chips with **+ add …** / **+ new …**), or move the plays to another **team**. Empty fields change nothing. The same works for drafts – see [several drafts](#drafts-select).
- A new team gives the plays new IDs; their game log and must-know marks move along.
- **Delete** asks once with the number of plays. Their game log is deleted too.

### Archive {#archive}
- **Archive** takes outdated plays out of the catalog **without deleting them**: in the play details (**⋯ More → Archive**), or **Archive (n)** in the selection bar (asks once with the number). Whole season or team: filter, **Select all**, **Archive**.
- Archived plays never count in the [analysis](#heatmap), are not added by Select all and are not printed (PDF).
- **More filters → Show archived** shows them greyed out with “Archived”. Open one and tap **Unarchive**, or select them and tap **Unarchive (n)**. Even when shown they do not count in the analysis.
- Nothing is lost: the game log stay. The JSON export and the backup contain archived plays with their mark, and an import keeps it.
- A play you draw or import again that matches an archived play is reported as “matches archived play … – unarchive?” – see [duplicates](#duplicates).

## Play details {#play}

### What you see {#play-info}
- The graphic, the play ID with the ☆/★ for [must-know](#must-know) and chips: Formation, Concept, **Depth** ([profile](#depth-profile) and combination, e.g. “Two deep · 2-1-1”), Situation. A highlighted chip means **unsure** – the value was not clear and is not confirmed yet.
- QB alignment, direction, field and distance are not shown as chips – change them with **Edit**. Filters, heatmap and PDF still use them.
- Below: the team in bold, season, opponents (“vs …”) and events (“@ …”), the comment and when the play was saved or edited.

- Fold-out areas: [Game log](#game-log). On a computer or tablet they start open, on a phone closed. Each remembers when you close it – separately for phone and wide screen.
- **Edit**, **Edit in Draw** and **⋯ More** with the rarer actions ([More](#play-more)): on a phone at the bottom, on a wide screen right below the chips. There the picture stays in place while you scroll the right side.

### Chips and editing {#play-edit}
- Tap a chip (Formation, Concept) to change that entry. **Only the entry changes, never the drawing.**
- **Edit** changes all entries at once, plus comment, opponents and events, and confirms unsure values.
- Opponents and events in Edit: each one is a chip – **×** removes it. **+ add …** picks a known name, **+ new …** opens a field for a new one (**Add**). Nothing is saved until **Save**.
- A new formation or field changes the play ID.
- **Motion changes formation** (only for plays whose motion changes the formation): ticked, the play is listed under the formation after the motion – it gets a new ID with that formation; game log, must-know move along. Unticked, the formation before the motion counts. The search also finds the formation before the motion.

### Previous, next, swipe {#play-nav}
- **‹ ›** at the top step through the plays in catalog order with the current filters, e.g. “3 / 41”.
- On a computer use the arrow keys ← →, on a phone swipe sideways. **×**, Esc or the browser’s Back closes the play.

### Edit in Draw {#play-draw}
- **Edit in Draw** opens the play in the [Draw](#draw) tab to change routes and line-up. “Save changes” saves it right back into the catalog with the same ID.
- **⋯ More → Undo last edit** (tap twice) brings back the version before the last edit in Draw – one step. Only shown when there is one.
- **⋯ More → Duplicate & draw** opens a copy of the play in Draw. **Save copy** adds it to the catalog as a new play with the next free ID – without game log, targets, opponents, events and must-know. **Cancel editing** saves nothing.

### More {#play-more}
- **⋯ More** at the bottom of the play details holds the rarer actions. Tap next to it or Esc to close it.
- **Duplicate & draw** and **Undo last edit** – see [Edit in Draw](#play-draw).
- **Archive** / **Unarchive** – see [Archive](#archive).
- **Export JSON (play only)** downloads this play as a file – the same format as the JSON export, ready for [Import](#import).
- **Export JSON incl. game log** adds the [game log](#game-log) of the play. Restore from backup reads this file too.

## Game log {#game-log}

### Uses and opponents {#uses}
- The **Game log** in the play details records each use: opponent, event, down, field position and target. No result (complete, yards).
- Folded, it shows a summary like “5× · Z 3 · C 1 · – 1” (– = no target).
- Layout (same in Draw and Drafts): opponent and event as small selectors top right (in Draw only with several opponents or events in the Save box), then **Down**, **↔ Flipped**, **Field position**, **Target player**. The first entry makes a chosen team an opponent of the play. **Undo last entry** removes the last one; delete single entries in the list.
- **▶ 1:02:05** at an entry opens the YouTube video shortly before that moment.
- **▶ clip** at an entry opens the clip in the video app the play came from (only for plays brought in with an [Import](#import) file that carries a link).
- Rename, merge or delete opponents in [Teams → Opponents](#opponents); also settable in Draw, Drafts and [Edit several plays](#bulk-edit).

### Events {#events}
- An **event** says when a play was used, e.g. “Worldcup”. Optional, several possible.
- The event selector works like the opponent one; “+ new event …” also adds it to the play. Preselected: Event filter, else the last event used.
- Rename, merge or delete events in [Teams → Events](#events-manage).

### Targets {#targets}
- **Target player**: one button per receiver and the center (option routes per ending, e.g. “+Z·2”), **QB run**, **No target** (throwaway, sack, no clear receiver – counts in the target share) and **Played** (target not known – counts only as a use).
- Faster: **double-click** or **long press** a route or player in the graphic.
- “Show targets on the graphic” numbers the targeted route ends; **Show targets** in Plays does this on every card. Uses stand next to the ★, e.g. “×7”.

### Downs {#downs}
- Optional: **1st–4th**, **1PAT** or **2PAT** – applies to the next entries until tapped again. Change single entries in the list.
- The summary shows e.g. “Downs: 1st 2 · 3rd 1”. The **Down** filter also finds plays with 1PAT/2PAT in their situation.

### Field position {#field-position}
- Optional: where the line of scrimmage was – **O0–O24** in your own half, **25** at midfield, **D24–D0** in the opponent’s half (D10 = 10 yd to the goal line). Type it or tap **O5**, **25** or **D10**; applies to the next entries until cleared. Change single entries in the list.
- Endzone plays without a field position use their line of scrimmage (1PAT = 5 yd, 2PAT = 10 yd). A warning shows when an Endzone play has a use more than 10 yd out, or an Open Field play one within 10 yd.
- In Drafts, **Set D10 for n targets without position** fills in the rest; [Edit several plays](#bulk-edit) can do the same for drafts.
- The summary shows e.g. “Field position: D10 2 · O20 1”. Filter and heatmap use five areas: O0–O10 · O11–O24 · 25 · D24–D11 · D10–D0 (Endzone: by yards to the goal line).

### Flipped {#flipped}
- **↔ Flipped** (below Down): the play ran mirrored; the target stays the same route. Applies to the next entries, off for every new play. **↔** at an entry changes it later. Not in Draw.
- In the [heatmap](#count) with Side “Real side” and Count “By frequency” or “Targets only”, flipped uses count on the mirrored side.

### Where the game log counts {#game-log-use}
- Filters **Opponent**, **Event**, **Target**, **Down** and **Field pos.** (More filters). With an opponent or event filter only the uses against that opponent or at that event count everywhere; with both, only uses against that opponent at that event.
- Heatmap: [Count](#count) “By frequency” and “Targets only”, the Target bars and “Group by Opponent”.

## Draw {#draw}

### What Draw is for {#draw-about}
- Draw a play directly – with a pen on a tablet, a mouse or your finger – instead of drawing on paper. The play is exact right away, nothing has to be recognized.
- Every play is saved as a **draft** first and goes into the catalog when you approve it in [Drafts](#drafts).
- Good for video analysis: draw many plays in a row, check them later.

### Line-up {#draw-setup}
- Top: **Field**; for Endzone the **distance** (5, 7, 10 yd or other) and **PAT** (1PAT = 5 yd, 2PAT = 10 yd). On a phone both are one row **Situation**: 1PAT · 2PAT · 5 yd · 7 yd · 10 yd · other.
- **QB** (Gun 7 yd or Under Center – “UC” on a phone) and **Formation** – each tile shows the standard line-up; the tiles are in the order of the number keys 1–7. Tap the chosen formation again (or press its key again) to flip the play to the other side, or tap **⇄ Flip** next to Undo.
- **On a phone** the settings fold into one line after you pick a formation, e.g. “Endzone · 5 yd · Gun · Spread ✎” – tap it to change them, ▴ folds them again. The page remembers this until you close it. Swipe the formation tiles sideways for more.
- In the **Save** box (under the field on a phone) the first line is **Scouting**, e.g. “Scouting: France · @ WC2026 · vs Panama · 2026 ✎” – what stays the same while you scout a game. Tap it to change **Team** (required – without a team the line stays open and the field is marked; “+ New team …” adds one; hidden teams are not in the list – a new team with the name of a hidden team is that team, you get a note and it stays hidden), **Event** and **Opponent** (optional, one each – “+ New event …” / “+ New opponent …” adds a new name; both are used for the targets) and **Season**; ▴ folds them again. On a computer the line stays as you left it; on a phone it folds again after **Save & next**. Missing entries show as “no event” / “no opponent”. Below it only what changes from play to play: the **targets**, Concept, Depth, Situation and Comment, and right above **Save & next** the name the play will get. Several opponents or events for one play: add them later in the play’s details or with **Edit** in the selection bar – if you edit such a play in Draw, the others are kept (shown as “+1”, “Also kept: …” when open).
- **On a computer** the settings are one row (Field · QB · Formation) and the field fits the window: scroll once so the settings are just under the tabs – then formation, field, note line and **Save & next** stay on screen together. The Save box moves along when you scroll; if it gets long (a selected player, the original drawing), it scrolls on its own and **Save & next** stays at its bottom.
- The setup stays for the next play and is remembered in this browser.
- **Formation from the line-up:** if you move players into another formation, the page switches the formation and tells you (“Keep …” goes back).
- **Motion changes formation:** if a motion moves players into another formation (e.g. the QB runs up to the line next to the center → **Eagle**), a box appears under the tiles. Tick it to list the play under the formation **after** the motion; otherwise the formation before the motion counts. This also appears when the motion only moves the strong side to the other side (“Spread → Spread (other side)”) – the direction follows the box. It is never ticked for you. Eagle has no tile – it only comes from a QB motion.
- Changing the formation after drawing asks: **Replace line-up** (players move to the new standard positions, routes move along) or **Keep line-up** (only the formation entry changes). **⇄ Flip** mirrors the whole play (formation, routes, motion, ball) to the other side; Undo takes it back.

### Tools {#draw-tools}
- **Route:** draw from a player; draw from the end of a route to make it longer. While you draw, a faint vertical line above the start helps you keep the stem straight. Tap a player to select it.
- **Option:** draw from the point where a route branches off – the new line becomes a dashed option ending with its own arrow.
- **Delay:** see [Delay](#delay).
- **Motion:** pre-snap motion from a player; the route then starts where the motion ends.
- **Ball:** from the center to the player who gets the snap (side snap, pitch), or from the ball carrier to a player (handoff, pitch). A handoff can also end **on a route** – for a player who only runs to that spot after the snap and gets the ball there.
- **Move:** drag players sideways or into the backfield (never past the line); routes move along. With a pen, your finger always moves players.
- **Press and hold (finger or pen), whatever tool is chosen:** hold your finger on a player for a moment without moving – a green ring shows it is picked up – then drag it like Move. If you move right away, you draw as usual.
- **With mouse or pen, whatever tool is chosen:** **Ctrl + drag** a player moves it like Move (Mac: Ctrl or Cmd), **Alt + drag** from a player draws its motion (Mac: Option) – always as a curve. After that you are back in your tool with your line style.
- **Line style** for the next lines: **Auto** (shape from your stroke – a clear bend between two straight parts becomes a cut, also the flat break of a post or corner; only an even curve stays curved – and the route is tidied, see below) or **Curve** (smooth, follows your stroke – shaky finger strokes are smoothed, the curve runs into the arrow without a corner – and is kept as drawn, nothing is tidied). The choice is remembered in this browser.
- **Click points**: instead of drawing freehand, each click or tap sets a point and the line runs straight from point to point. Start on the player (or the end of his route) and then click or tap each break. **Mouse:** **double-click** (or Enter) finishes. **Finger and pen:** the point is set when you lift your finger – slide before lifting to place it exactly; to finish, tap the last point again (or tap **Done**). While a line is open, **Done**, **Undo point** and **Cancel** appear under the field (Esc also cancels). Works for Route, Option, Motion and Ball. With a pen, your finger still moves players and is ignored while a line is open. A faint vertical guide line appears above the player (or the end of the route, or where an option branches off): a point set close to it snaps onto it, so the line runs straight up (only for pieces of 2 yd or more – steep slants stay). After a vertical stem a faint horizontal guide runs through the last point, so an in or out cut snaps parallel to the line. After a cut a second vertical guide appears at the last point (out-and-up). Click points only draws straight pieces: choosing **Curve** switches it off, and switching it on while Curve is chosen sets the line style to Auto. Freehand stays the default.
- **Auto tidies** each line right after you draw it (also lines from Click points), so drawn plays look like the rest of the catalog: a **go** (no bend, at most 5° off vertical) runs straight up from the player; an **in** or **out** (release roughly vertical, then a cut at roughly a right angle to it) gets a vertical stem and a cut parallel to the line at the depth of the break – even if your release leaned a little, the cut keeps its length and an out ends just inside the sideline; a slightly rounded corner becomes a clean cut; a **hitch** keeps its arrow where you drew it (e.g. on the goal line), goes at least 1.5 yd sideways and gets its turn at a fixed angle above the arrow (1.5 yd sideways → 0.7 yd higher). Long comebacks (2.5 yd or more back) stay as drawn. An in/out cut or a hitch arrow within 0.5 yd of a field line (5, 10, 15 yd; in the end zone the goal line, middle and end line) snaps onto that line. Slants, posts, corners and crossers (also long crossers that gain depth) stay as drawn; a rounded break stays rounded. The note under the field says what changed – **Undo** once shows your line as drawn (for this one line). To keep a line exactly as drawn, choose **Curve** before drawing it. When you save – with either line style – players near the line go onto it and all players onto a 0.5 yd grid (outside receivers less than 1 yd apart in their split get the same split); routes move sideways with them.
- **On a phone** swipe the tool bar (Route … Move) sideways if it does not fit; line style, Click points, Undo/Redo, Flip and Clear (and the video icon) are one row of icons across the full width that stays at the top while you draw.
- **Undo** / **Redo** – the two curved arrows (Ctrl+Z / Ctrl+Y), **⇄ Flip** (mirror the whole play) and **Clear** (on a phone the bin icon; start this play again – receiver labels and colors, also the center's color, stay; click **Clear** again to reset them to X/Y/Z without colors too).
- **Note line under the field:** messages while you draw appear in one line directly under the field – always only the newest one, e.g. what was tidied, why a line was not added (“Start the route at a player – line not added”) or reminders like “No route: Z (fine if they stay)”.
- **Keyboard shortcuts** – the list is also behind **⌨** (right in the settings) or the key **?**, see [Keyboard shortcuts](#draw-keys): **1** Spread · **2** Pro · **3** 3-Bunch · **4** 4-Bunch · **5** Wing · **6** Trips · **7** Offset Back (the same key again flips the play); **Ctrl+S** (Mac: Cmd+S) saves. Tools: **X** Route · **C** Option · **V** Delay · **B** Ball · **N** Motion · **M** Move; line style: **,** Auto · **.** Curve (the two keys right of M on a German keyboard); **Y** switches Click points on and off. The keys count by the letter you type, so they also fit a German keyboard. **Target:** hold **T**, press **1–4** for the down (optional), then click the receiver or the end of his route – the end of an option counts for that option. Shortcuts do nothing while you type in a field (Ctrl+S still saves).
- Small wobbles are smoothed out – more with a finger (phone) than with a mouse or pen, where short stems and fake steps from about 1 yd stay.
- A short hook at the very end of a stroke is ignored, so the arrow points the way the route runs. If the end comes back toward the line like a hitch (at least about 0.7 yd, steeper than a flat cut), it stays and **Comeback ^** is set for you – a flatter end stays an out or in.

### Keyboard shortcuts {#draw-keys}
- With a mouse or trackpad, **⌨** at the right of the settings row or the key **?** shows all shortcuts of Draw in a small window: formation 1–7, tools, line style, Click points, targets with T, Undo/Redo and Save. **Esc**, **?** again or a click next to it closes it. On a phone there is no ⌨ (no keyboard).
- **?** does nothing while you type in a field – there it just types the character.

### Selected player {#draw-player}
- Tap a player: change the **label** (X, Y, Z or initials – Enter or a click anywhere else saves it and ends Move, Esc cancels) and the **colour**, set **Comeback ^** (arrow back toward the line) or **End unclear ?** (the player leaves the picture before you see the real end), switch the route between **Curve** (as drawn) and **Straight** (tidied like Auto), remove delays, or delete the route, the last option, the motion or the ball path.

### Unclear route end {#end-unclear}
- Draw the route as far as you can see it, tap the player and choose **End unclear ?**. The play then shows a **?** instead of the arrowhead. Tap the button again to remove it; making the route longer removes it, too.
- [Depth](#glossary) counts such a route as deep if it runs upfield at the end, otherwise where it was last seen. The [heatmap](#heatmap) leaves the end out and tells you how many are missing.
- A play with an unclear end is never merged automatically – you only get a note that it could be the same as another play.

### Delay {#delay}
- Choose the tool **Delay** and tap a route where the receiver delays (stutter at the start, hook & go after 5 yd …) – a short zigzag appears there. Tap it again to remove it, or select the player and use **Remove delay**.
- A clear zigzag you draw yourself (at least three sharp turns) also becomes a delay. Small wobbles of your finger do not.

### Save as draft {#draw-save}
- Pick the **Concept** (a suggestion from the routes is preselected); **Depth** is counted for you. Add a situation (e.g. “3rd & 5”), a comment and targets if you like.
- Without a team the play cannot be saved: **Save & next** then jumps to the Team field.
- **Save & next** saves the play as a draft with the next free number of the team and clears the field for the next play with the same setup. Receiver labels and colors (also the center's color) stay for the next play. The down for targets is cleared too – pick it again for the next play.
- Targets: **Down**, **Field position** and **Target player** as in the [game log](#targets); opponent and event come from the Save box. No Flipped here.
- Targets: with **1PAT** or **2PAT** in the setup, the same PAT is preselected as the down for targets and is set for every target without a down (also after **Save & next**). With a down 1st–4th selected instead, a hint asks if that is intended. You can still add the target and save – a play can also be run on a normal down.
- Plays of one team on one day form a group in Drafts (“Draw · Team · date”). “Review in Drafts” jumps there.
- The same play as one in the catalog becomes a draft marked “Same as …” or “Variant of …” – see [Duplicates and variants](#duplicates).

### Duplicate hint while drawing {#draw-duplicates}
- From **3 routes** on, the Save box checks your drawing against the plays and open drafts of the same team – e.g. “Looks identical to …”, “Variant of … (Z route differs)”, “Mirrored version of …”, “Played in 2025 too (…)”. It uses the same rules as **Save & next** ([Duplicates and variants](#duplicates)) and never blocks saving.
- Tap the play ID to open that play over the Draw tab – e.g. to add a target in its game log if the play came up again. Close it (×) and you are back at your drawing. For an open draft, Drafts opens; **Back to Draw** brings you back. Your drawing stays in both cases.
- **Add use to …** (only for “Looks identical to …” / “Mirrored version of …” with a play in the catalog): the play came up again – instead of saving it a second time, only the use goes into the game log of that play (your targets, otherwise one entry “Played”). The field is then ready for the next play.
- The hint disappears with fewer than 3 routes and while you edit a saved play.

### Change a saved play {#draw-edit}
- **Edit in Draw** (play details or a draft) loads the play with line-up and routes; **Duplicate & draw** (play details) loads a copy that is saved as a new play ([more](#play-draw)). A bar shows what you are editing; **Cancel editing** leaves without saving.
- **Save changes** saves a catalog play right away (same ID; “Undo last edit” in the play details brings the old version back) or a draft back to Drafts. Your setup and a play you had started stay untouched.

### Draw from a YouTube video {#draw-video}
- **Video** (top right above the field; on a phone the ▶ icon at the right end of the icon row) asks for a YouTube link. Normal links, short links (youtu.be), live streams and Shorts work. A time in the link (`t=1h2m5s`, `t=3725`) starts the video there – handy for long live streams.
- **Phone upright:** the video stays at the top while you scroll and draw below it; the field shrinks so that it fits under the video. **Phone sideways, tablet sideways and computer:** video on the left, Draw on the right, using the full width of the window.
- **First start:** tap the play button of the video itself. After that the gestures work.
- **Gestures on the video:** tap = pause / play · double-tap on the right or left = jump forward or back (tap again to add another jump) · two fingers = zoom, one finger moves the zoomed picture · double-tap in the middle = whole picture again. With a mouse: click, double-click, Ctrl + wheel to zoom, drag to move.
- **Bar under the video:** slider and time, **▶** play / pause, **1×** speed (tap to switch 1× · 0.5× · 0.25×), **± 5 s** jump per double-tap (tap to switch 5 · 10 · 2 s), **Fit** ends the zoom, **Link** opens another video, **✕** closes the video.
- **Size:** drag the short line under the video (sideways: next to it). The size is remembered.
- **Save & next** leaves the video where it is. In another tab the video pauses.
- **Video time of the play:** with your first stroke – or when you set the formation – the tool notes where the video is. Under the targets you see **Video 1:02:05**; **⏱ now** takes the current moment instead, **✕** saves the play without a time. The time is saved with the play's uses: with your targets, or as one entry “Played” if you record no target. Later **▶ 1:02:05** in the [game log](#uses) and in Drafts opens YouTube a few seconds before that moment.
- **The play came up again?** From 3 routes on the hint shows **Add use to …** ([more](#draw-duplicates)) – the new video time goes to the play you already have.
- The tool remembers the last video and where you stopped in this browser – **Resume at …** in the link field opens it there again.
- **Limits:** the video needs an internet connection. If the channel does not allow its video on other sites, you get a note with **Open in YouTube**. In a stream that is still live you can only jump within the part YouTube keeps. How sharp the zoomed picture is depends on the quality YouTube delivers.

## Drafts {#drafts}

### Where drafts come from {#drafts-source}
- New plays never go straight into the catalog. They wait here as drafts:
  - plays from [Draw](#draw),
  - plays from [Import](#import) with target “Drafts”.
- Drafts are grouped by sheet or drawing session, in their original order. After 14 days the tab reminds you of old drafts.

### Check and approve {#drafts-check}
- Each draft shows the graphic. Name, field, formation, QB, concept, situation, opponent, events and comment can be changed; every change is saved at once. Opponents and events are chips like in Edit: **×**, **+ add …**, **+ new …**. If a motion changes the formation, tick **Motion changes formation** to list the play under the formation after the motion (the ID follows when you approve).
- To keep cards short, each draft shows only what usually needs checking: the graphic, **Concept**, every **unsure** value and the buttons (with an open distance also **Situation**). Everything else – name, the other fields, opponent, events, comment and the **targets** – is folded under **All fields ▸**, with a short summary such as “Open Field · Spread · Gun · vs Eagles · 2 targets”. Tap it to open or close that card. An unsure value stays at the top after **OK** until you reload, so nothing jumps.
- **Expand all** above the list opens every card (**Collapse all** closes them); this device remembers the choice. Double-clicking a route to add a target opens the card, too.
- **Unsure** values are marked. Tap **OK** next to a value, or **All OK** for the whole play, once it is right.
- Endzone plays with an **unclear distance** cannot be approved until you set it (“Set 7 yd”, the situation) or choose **Distance unknown**.
- “Will be saved as …” shows the final play ID.
- **Approve** moves the play into the catalog. **Approve all** approves every draft that is not blocked (for example by an open distance) and tells you what is left.

### Needs attention and Clean {#drafts-filter}
- Above the list: **All**, **Needs attention** and **Clean**, each with the number of drafts. The choice stays while you switch tabs.
- **Needs attention** shows drafts with unsure fields, duplicates (“Same as …”, “Variant of …”), a note (for example another season), an open distance, an ID that is already in the catalog, or an error from approving. Small tags at the top of each card say why.
- **Clean** shows all other drafts. **Approve clean** approves only these (tap twice) and leaves the others for you to check.
- Fix a draft (for example **All OK**) and it moves to Clean at once.
- **Edit in Draw** changes routes and line-up. **Discard** (tap twice) deletes the draft.

### Select and edit several drafts {#drafts-select}
- **Select** turns on selection mode: each draft gets a box at the top. Tap it (or the draft's top line) to add or remove the draft; Shift + click adds the range from the last one.
- The bar at the bottom: **Select all**, **Deselect all**, **Edit**, **Approve selected**, **Discard selected**, **Done**. The selection is separate from the one in Plays and is gone after reloading.
- **Edit** opens the same window as [editing several plays](#bulk-edit): set or clear the **season**, add, replace or clear **opponents** and **events**, or move the drafts to another **team**. The preview shows every change before you save.
- **Targets follow:** targets without opponent get the opponent you set, targets without event get the event – but only if the draft then has exactly one opponent (or event). Targets that already name one stay as they are, and **Clear** changes no targets.
- A new team gives the drafts new IDs (next free number of the team); their targets move along. New team or season: the check for [duplicates](#duplicates) runs again, so a draft can become “Same as …” a play of the new team.
- **Select all** adds only the drafts you see (with a filter, only those). **Approve selected** works like Approve all, only for the selection. **Discard selected** asks once with the number.

### Duplicates and variants {#duplicates}
- **Same as …:** the play is already in the catalog. “Approve (don't save)” only removes the draft – new opponents, events or targets are added to the existing play.
- **Variant of …:** same line-up, exactly one route different. “Approve merge” adds the different route as a dashed **option** to the existing play (a preview shows the result).
- **Keep separate** turns it into a normal draft that is saved as its own play.
- If the catalog play is [archived](#archive), the draft says “Matches archived play … – unarchive?”; **Unarchive** brings it back instead of saving the play again.
- A route with an [unclear end](#end-unclear) is compared only as far as it is visible. You get a note that it could be the same play; nothing is merged or skipped.
- Plays from different seasons are never merged – you only get a note. In the Endzone mirrored plays are kept separate, too.

## Analysis: heatmap {#heatmap}

### Zones and depth {#zones}
- Shows the **share of route ends per zone** for the filtered plays (or only the [selected plays](#analysis-scope)); [archived plays](#archive) never count. Zones are the same as in [Depth](#glossary): Open Field depth from the line (short ≤ 7 yd incl. backfield, intermediate 7–12 yd, deep > 12 yd); Endzone depth from the goal line (short more than 1.5 yd before it incl. backfield, **goalline** from 1.5 yd before to 2.5 yd past it, deep more than 2.5 yd past it).
- **Field:** the heatmap shows Open Field or Endzone – the plays of the other field are not counted. Use the **Field** switch at the top, the same as in the Plays tab ([filters](#catalog-filters)). **All** is greyed out here: with All set in the Plays tab, the Analysis shows the field with plays (the last one shown first), marked with * – a small line below the heatmap explains it. Tapping a field here filters everywhere – go back to All in the Plays tab. With [Selection](#analysis-scope) only the Field switch stays at the top, without All – it only changes the analysis, not the filter.
- Players **without a route** are not shown in the heatmap (in Depth they count as short).
- Routes with an [unclear end](#end-unclear) are left out; a line below the heatmap says how many.
- A **route end is not the pass target** – for targets use [Count](#count) → “Targets only”.
- Few plays give a “small sample” note: read the numbers with care.

### Filtered or selection {#analysis-scope}
- With plays selected ([Select](#select) in the Plays tab), the switch **Filtered / Selection (n)** appears at the top of the Analysis tab. **Filtered** (default) uses the plays that match the filters. **Selection** uses only the selected plays – across teams, the filters are ignored and hidden.
- **Analyze** in the selection bar jumps here with Selection.
- The banner “Analyzing 8 selected plays” shows it; with a bar filter it reads “8 selected · 3 shown”. **Back to Filtered** returns to the normal view.
- Bar clicks in Concepts & depth narrow the selection further; the filters of the Plays tab stay as they are.
- Count, Side and Options work as usual. Archived plays do not count here either.
- Clearing the selection or reloading the page goes back to Filtered.

### Side {#side}
“Real side” shows plays as drawn (not mirrored); with Count “By frequency” or “Targets only”, uses marked [flipped](#flipped) count mirrored. “Strong right” mirrors plays with direction Left, so the strong side is always right.

### Group by {#group-by}
Splits the heatmap into one per formation, team, direction, concept, depth, season, opponent, down or field position. A play with several opponents appears in each of their groups.

- **Down** shows the groups in a fixed order: 1st, 2nd, 3rd, 4th, 1PAT, 2PAT, then “No down”. A play used on several downs appears in each of them; with Count “By frequency” or “Targets only” each group counts only the uses on its down. See [Down](#down-select) for where the down comes from.

- **Field position** shows the [field areas](#field-select) in a fixed order, then “No position”. A play used in several areas appears in each of them; with Count “By frequency” or “Targets only” each group counts only its uses.

### Options {#heatmap-options}
- **Options ▸** folds out six settings: **Split option endings** (each ending of an option route counts on its own), **Show routes** (the routes next to the heatmap), **Count**, [Receiver](#receiver), [Down](#down-select) and [Field](#field-select).
- Folded, settings that differ from the default stay visible as chips; × sets one back.

### Receiver {#receiver}
- Under **Options**, choose one or more receivers by label – **C** (center), **X**, **Y**, **Z** or other labels from the plays. Heatmap and Show routes then count only their routes and route ends, e.g. to see where Z runs or gets the ball.
- **All** (default) shows every route. Tap a label again to remove it. Folded, the choice stays visible as a chip “Receivers: X, Z ×”.
- Works with Count: with “Targets only” only the targets of these receivers count. Field, Side, Group by, the filters and [Selection](#analysis-scope) work as usual.
- The label counts, not the alignment: X is X whether it lines up outside or in the slot. A label without a route in the plays shown keeps its chip as “(0)”.
- Concepts & depth stay per play and ignore the receiver choice.

### Down {#down-select}
- Under **Options**, choose one or more downs: **1st**, **2nd**, **3rd**, **4th**, **1PAT**, **2PAT** or **No down**. Heatmap and Show routes then count only the uses on these downs, e.g. to see where routes end on 3rd and 4th down.
- **All** (default) shows every play. Tap a down again to remove it. Folded, the choice stays visible as a chip “Downs: 3rd, 4th ×”.
- 1st–4th come from the down of each use in the [game log](#game-log). **1PAT and 2PAT come only from the play’s situation**: every use of a PAT play counts as that PAT, a PAT down set on a use counts as “No down”.
- Plays without a use (or without a down) count as **No down**. With downs chosen they drop out; the line below the heatmap says how many.
- Works with Count, Group by (with Group by Down only the chosen downs show) and the Down filter at the top (both apply). Concepts & depth ignore this choice.

### Field {#field-select}
- Under **Options**, choose one or more field areas: Open Field **O0–O10**, **O11–O24**, **25**, **D24–D11**, **D10–D0**; Endzone **1–4 yd**, **5 yd**, **6–9 yd**, **10 yd**, **11+ yd** (yards to the goal line); plus **No position**. Heatmap and Show routes then count only the uses in these areas, e.g. to see what a team calls in the red zone.
- **All** (default) shows every play. Tap an area again to remove it. Folded, the choice stays visible as a chip “Field: D10–D0 ×”.
- The area comes from the [field position](#field-position) of each use. Endzone plays without one use their line of scrimmage. Plays without a position drop out when areas are chosen.
- Works with Count, Group by and the Field pos. filter at the top (both apply). Concepts & depth ignore this choice.

### Count {#count}
“Every play once” – each play counts once. “By frequency” – plays count as often as they were used ([game log](#game-log)); plays without entries count once. “Targets only” – only route ends that were targeted in the game log. With several opponents, events or downs ticked in the filters, their uses count together.

### Concepts & depth {#concepts}
- Share of plays (or uses / targeted routes, depending on Count) per concept, per [depth profile](#depth-profile) and per target.
- Click a bar to filter heatmap and catalog by it, click again to clear. With several values ticked in that filter, a click keeps only this one. Active filters also show as chips above the heatmap.
- Under each depth profile its depth combinations stand small (e.g. “2-0-2 ×4”) – click one to filter by exactly this combination.

### Depth profile {#depth-profile}
How a play is built in depth – many short outlets or two, three players deep. Each play gets **one** profile from its [depth](#glossary) numbers; the first that fits counts:
- **Vertical** (Endzone: **Back line**) – 3 or more routes deep.
- **Quick** (Endzone: **Underneath**) – 3 or more routes short.
- **Two deep** – exactly 2 routes deep.
- **Middle** (Endzone: **Goalline**) – 3 or more routes intermediate (Endzone: at the goalline, from 1.5 yd before to 2.5 yd past it).
- **Mixed** – the routes are spread over the levels.

Below the bars: **Shots/play** = deep routes per play; **Few outlets** = plays with at most one short route (Open Field only).

With a **Team** filter, a thin line in each bar shows the other teams (all other plays on this field, same Count). **▲ / ▼** marks a profile that is clearly more or less frequent: at least 10 points and 1.5 times the other teams, at least 3 plays in the profile, at least 8 plays of the team and two other teams with 20 plays. In “Selection” there is no comparison.

The **Depth** filter (More filters) lists the profiles (“Vertical (all)”) with their combinations below; the play view shows both, e.g. “Two deep · 2-1-1”.
- Collapsed by default; click the heading to open it. **Show example plays** lists the plays behind the heatmap.

## Export and import {#export}

### PDF {#pdf}
- **PDF export** prints the filtered plays in catalog order: A4, three plays per row, only the graphics with play ID and situation. [Archived plays](#archive) are never printed.
- First you get a **PDF title** with a suggestion from teams, field and formation; Enter or “Create PDF” makes the file.
- Under the title a grey line lists field, formations, active filters, number of plays and date. Endzone plays start on a new page, grouped by distance.
- To print your own choice in your own order use [Select](#select) → PDF.

### JSON {#json}
- **Export ▾ → Export all plays as JSON**: all plays as one file – the way to share plays, and the same file as your [backup](#backup). Hidden teams and archived plays are included (archived ones with their mark), and so are the must-know marks.
- **Include game log** (ticked by default): uses, targets and downs of each play go into the file; Import and Restore bring them back. Untick it when you share plays with others.
- An export **without** the game log does not count as a backup – the backup bar stays.
- The play details have the same data under **JSON**.

### Import {#import}
- **Import**: choose a JSON file with plays (from “Export all plays as JSON”, from Draw or from someone else) and where they go: **Drafts** (to check first) or **Catalog**.
- Before importing, the dialog shows each play, where it goes and its new ID. Every play gets a **new ID**; plays that are already in the catalog or in Drafts are skipped.
- Must-know marks and the game log in the file go along to the new ID (a draft gets its mark when you approve it).
- Variants of catalog plays always go to Drafts, to merge them there.
- **Plays you already have** still count: if a play in the file is the same as a catalog play and brings new uses (targets), it goes to Drafts as “Same as …”. When you approve it, the uses go into the game log of your play (targets of a mirrored play are matched to your receivers). Uses that are already in the game log are not added again.
- **Count plays without targets as played once**: tick it for plays from a scouted game. Every play in the file without a use gets one use without target – new plays and plays you already have. Plays that came from your own export (same ID) never get one. The dialog shows how many uses go to existing plays.
- **Files of recognized play sheets** always go to Drafts, with the picture of the sheet cell and the notes from recognizing; the choice Drafts/Catalog is locked. The same file twice adds nothing new.
- To bring back your own backup with the same IDs use [Restore](#backup), not Import. If you choose a backup file here, the dialog says so: **Restore instead** opens Backup & restore with that file, **Import anyway** imports its plays like any other file.

### Older and newer files {#file-versions}
- Every JSON file (export, selection, backup, folder file) starts with a short note on the version of the play format it was saved with.
- **Older files** stay readable: Import and Restore bring their plays up to date first, so nothing is lost when the format changes. Files from before this note count as the oldest version.
- **File from a newer version**: the dialog says so – reload the page to get the update, then import or restore again. The plays are read anyway.
- **Unknown fields**: if a file has fields this version does not know, the dialog lists them (“unknown fields (kept)”). They stay in the play and are not dropped.
- **Not readable**: plays with invalid values (for example text instead of a number, or a color that is not a color) are skipped. Import and restore name the play and the field; all other plays in the file are taken over.

### Backup and restore {#backup}
- **Export ▾ → Backup & restore** has everything in one place: when you last backed up, **Back up now** and **Restore from backup**. The Teams dialog links there, too.
- **Back up now** (or **Export now** in the backup bar) saves all plays with their game log and must-know marks in one JSON file. Keep it outside this browser, e.g. in your mail or cloud.
- The bar at the top reminds you when there is no backup yet, or the last one is older than 7 days and plays changed. “Export all plays as JSON” with “Include game log” counts as a backup, too – without the game log it does not. The bar counts plays like the header – hidden teams and archived plays are in the backup too and shown in brackets. On a phone it is one line with **Export now**.
- **Restore from backup**: choose a backup file. Only what is missing is restored, with the old IDs, game log and must-know marks – existing plays, game log entries and marks are never overwritten.
- Restore is for your own backups; plays from others come in with [Import](#import).

### Save to folder {#folder}
- **Computer with Chrome or Edge only** – other browsers, iPhone and Android do not show it; there use **Back up now**.
- Export ▾ → **Backup & restore** → **Save to folder…** → choose a folder, e.g. one your cloud syncs. The tool saves all plays of the open [catalog](#catalogs) with game log and must-know marks as **flag-scout-<catalog name>.json** (e.g. *flag-scout-my-plays.json*) – the same file as Back up now. Each catalog has its own file and remembers its own folder.
- After renaming a catalog the file gets the new name once the page reloads; the old file stays in the folder.
- The file is updated a few seconds after every change. While it runs, the backup bar stays away.
- After the browser restarts it asks for permission again: a bar at the top says **Saving to folder paused** – click **Allow**. Nothing is saved until you do, and changes wait.
- If the folder already has a file with plays, nothing is overwritten: choose **Restore from folder** to add what is missing here, or **Replace file**.
- **Restore from folder** works like [Restore from backup](#backup): only what is missing comes back. **Stop saving to folder** ends it; the file stays.
### Move to another device {#move}
1. On the old device: Export ▾ → **Backup & restore** → **Back up now**.
2. Send the file to the new device (mail, cloud, messenger).
3. On the new device: open the tool, Export ▾ → **Backup & restore** → **Restore from backup** → choose the file. Plays keep their IDs, game log and must-know marks.
- The two devices do not stay in sync – keep working on one of them.

## Terms {#terms}

### Words used on the page {#glossary}
- **LOS** – line of scrimmage, where the play starts.
- **Open Field / Endzone** – a play in the open field, or near the goal line (Endzone 10 yd deep; distance 5, 7 or 10 yd, 1PAT = 5 yd, 2PAT = 10 yd).
- **Direction** – the side of the strong side (more receivers), Left or Right.
- **Strong side / weak side** – the side with more / fewer receivers next to the center.
- **Formation** – Spread, Wing, Wing-Pro, Pro, 3-Bunch, Trips, 4-Bunch, Offset Back, Eagle.
- **Concept** – Hitches, Hitches + Shot, Mesh/Crosses, Flood, Follow, Run/2nd QB, Basic (no special concept), Special.
- **Depth** – how many routes (center and three receivers) end short, intermediate and deep, e.g. 2-1-1. In the Endzone the middle zone is called **Goalline**: short – goalline – deep.
- **Depth profile** – the depth numbers in one word: Vertical, Quick, Two deep, Middle or Mixed (see [Depth profile](#depth-profile)).
- **Option ending** – a dashed second ending of a route: the receiver reads and picks one.
- **Comeback ^** – a route whose end points back toward the line (hitch, comeback).
- **End unclear ?** – the end of the route is not visible; a **?** replaces the arrowhead (see [Unclear route end](#end-unclear)).
- **Delay** – a short zigzag on a route: stutter, hook & go.
- **Motion** – pre-snap movement of a player (grey dashed line).
- **Side snap / pitch / handoff** – ball paths other than the direct snap to the QB.
- **Must-know** – a play every player has to know (★).
- **Draft** – a new play that waits for approval.
- **Game log** – uses of a play: opponent, event, target, down.
- **Event** – when in the season a play was used, e.g. “Worldcup” or “Gameday 02.05.”.
- **Target** – the player the ball was thrown to.
