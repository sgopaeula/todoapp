# To-do App Plan (v2: drag-and-drop board)

## Goal
A simple personal to-do tracker as a single HTML page that runs by double-clicking the file. Tasks are moved by **dragging**, both to change their **status** and to **reorder** them.

## Tech choice
**One `index.html` with HTML + CSS + vanilla JavaScript, saving to `localStorage`.** Dragging uses the browser's built-in HTML5 drag-and-drop, so no libraries are needed.

## Design
A three-column board. Each column is a status:

| Column | Status key |
|---|---|
| To Do | `todo` |
| In Progress | `doing` |
| Done | `done` |

## Features
- Add a task (type + Enter); it lands in To Do
- **Drag a task to another column** to change its status
- **Drag a task up or down within a column** to reorder it
- Edit a task (double-click its text)
- Delete a task (x button)
- Per-column task counts
- Auto-save on every change

## v3 additions
- **Priority (Low / Medium / High):** chosen when adding a task (default Medium), changeable on each card, shown with a colored left border.
- **Completed section:** the Done column becomes a full-width "Completed" section below the To Do / In Progress columns. Completed tasks stay in the list; dragging a task there completes it, dragging it out reopens it.
- **Export / Import:** "Export" downloads all tasks as a JSON file; "Import" loads a JSON file (asks before replacing the current list, ignores invalid entries).

## v4 additions
- **Timestamp on each task:** every card shows when it was created (e.g. "Created Dec 10, 2026, 3:42 PM") in small muted text under the task text.
  - Add a `created` field (epoch milliseconds, `Date.now()`) to the task object, set when the task is added.
  - `clean()` keeps a valid number and, for older saved tasks or imports without one, defaults to the time of loading so nothing breaks. Unlike `id`, `created` is preserved across reloads and Export / Import.
  - Display uses `toLocaleString` with a short date + time format. Editing text or dragging does not change the timestamp.
  - Export / Import JSON includes the new field.
- **Green for To Do items:** cards in the To Do column get a green look (green tint background and green accent, plus a green column header) so open tasks stand out from In Progress and Completed.
  - Implemented with a CSS rule on `.column[data-status="todo"]`, so a card turns green or not purely by where it sits and updates when dragged.
  - The priority colored left border stays as is; green is applied to the card background / column header so the two don't clash.

- **Numeric priority 1–5 (replaces Low / Medium / High):** 1 = highest, 5 = lowest, default 3. Shown in red bold font ("P1"–"P5" on cards, "Priority N" in the add form). The colored left border is kept (1–2 red, 3 amber, 4–5 green). Old saved/imported values map high→1, medium→3, low→5.
- **Light / Dark theme:** a toggle button in the tools row switches themes via `data-theme` on `<html>` (dark rules are overrides at the end of the CSS). The choice is saved in `localStorage` key `todo-theme`; first visit follows the system preference.
- **Page background:** light pastel purple (`#e6dcf7`) in light theme; deep purple in dark theme.
- **Undo / Redo:** "Undo" and "Redo" buttons (and Ctrl+Z / Ctrl+Y, Ctrl+Shift+Z) step through whole-board snapshots, up to 100 deep. Covers add, delete, edit, priority, due date, note, drag/reorder and import. The history lives in memory only (cleared on reload); shortcuts are ignored while typing in a field so native text undo still works.
- **Due dates with overdue highlighting:** optional date on each task (set when adding or via a date picker on the card). Not-completed tasks past their date get a red date, an "Overdue" badge and a red outline; due-today tasks get an amber "Due today" badge. Completed tasks are never highlighted.
- **Notes:** each card has a "＋ Note" / "📝 Note" button that opens a text box (up to 1000 characters) under the task; saved when you click away. Included in Export / Import.
- **Column colors:** To Do is green, In Progress is yellow, Completed is light blue (column background, header, count badge and card tint).

## v5 additions
- **Search + priority filter:** a `#filterBar` under the header with a search box (`#search`), a priority dropdown (`#prioFilter`: all, P1, P1-2, P1-3, P4-5), a `#clearFilter` button and a `#filterHint` showing "N of M shown".
  - Search matches task text, notes and subtask text (case-insensitive).
  - State is `fq` / `fprio`: session only, not saved to `localStorage` and not part of undo.
  - Non-matching cards are **dimmed** (class `dim`), not hidden. This is deliberate: `commitDrop()` rebuilds `tasks` from the DOM order, so hiding cards would lose them on drop.
  - Esc in the search box (or Esc elsewhere while a filter is active) clears the filter.
- **Subtasks:** each task has `subtasks: [{text, done}]` (max 20 items, 200 chars each), validated in `clean()`. Each subtask has a checkbox and a delete button; a progress bar shows done/total (d/n). An add-subtask input sits under the list.
  - Changes are undoable via `snap()` / `commit()` and included in Export / Import.
  - The add input uses `focusSub` (like `focusNote`) to keep focus across the re-render, and disables dragging on its card while focused.
- **Keyboard shortcuts + accessibility:**
  - `n` focuses the new-task input, `/` focuses search, `?` toggles the help panel (`#help`, opened by `#helpBtn`), `Esc` closes help, then clears the filter, then blurs.
  - Cards have `tabindex=0`; arrow keys move focus between cards (Up/Down through visible cards, Left/Right across columns).
  - Each card has a "Move to…" select that moves it to the end of the chosen column. This is the only way to move cards on touch screens, where HTML5 drag-and-drop doesn't work.
  - Shortcuts are ignored while typing in input / textarea / select, and don't clash with Ctrl+Z / Ctrl+Y. Controls have `aria-label`s.

Not included, by choice: nothing from the original wish list remains excluded. Filters are now the search / priority filter and checkboxes are the subtask checkboxes. Still not offered: sorting, multiple boards, accounts or sync (data stays in this browser's `localStorage`).

## Testing
QA pass in the browser pane (in-memory; localStorage is disabled in that preview): filter dims non-matching cards (text, note, subtask, priority), the "N of M shown" hint, Clear and Esc; dropping a card while filtered loses no tasks; subtasks add / check / delete, progress bar, 20-item and 200-char limits, undo / redo, `clean()` on bad data; "Move to…"; shortcuts (`n`, `/`, `?`, Esc) and that they don't fire while typing; arrow-key navigation; dark theme; no console errors. Regressions (due dates, notes, timestamps, undo / redo, theme) passed.

Fixed after QA: Esc now leaves the new-task field, left / right arrows skip dimmed cards, the add form wraps on narrow screens (page no longer overflows horizontally), and the "Due today" badge no longer wraps.

**Not yet verified (check manually):** persistence after reload, real mouse drag-reorder within a column (only synthetic drag events were tested), the Import file picker and Export download. Known limitation: keyboard focus on a card or checkbox is lost after a re-render.

## Structure
- **File:** `C:\Users\Admin\Desktop\ccc class\To-do\index.html`
- **State:** array of `{id, text, status, priority, created, due, note, subtasks}`; array order is the display order within a column
- **JS:** `load()` / `save()`, `render()`, add / edit / delete handlers, drag handlers (`dragstart`, `dragover`, `drop`, `dragend`) that find the card under the pointer to decide the insert position
- **CSS:** three equal columns, highlighted drop zone while dragging, stacks vertically on narrow screens

## Steps
1. Update this plan (done)
2. Build the page and styling
3. Add state, save/load, add / edit / delete
4. Add drag between columns and reordering
5. Test in browser: persistence after reload, empty input, drag across and within columns
