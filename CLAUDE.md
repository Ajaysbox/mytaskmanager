# My Task Manager — Project Guide

## Project overview
A single-page task manager that runs entirely in the browser. No build step, no server, no dependencies. Open `index.html` directly in any modern browser.

## Tech stack
- **HTML/CSS/JS** — vanilla, no frameworks or libraries
- **localStorage** — sole persistence layer (`key: "tasks"`)
- **Single file** — everything lives in `index.html` (styles in `<style>`, logic in `<script>`)

## Data model
Tasks are stored as a JSON array in `localStorage`:

```js
{
  id:         1708000000000,  // Date.now() timestamp — used as unique key
  text:       "Buy milk",     // raw string, max 120 chars
  done:       false,
  due:        "2025-12-31",   // YYYY-MM-DD string | null
  dueHistory: [               // previous due dates, oldest first
    { date: "2025-12-25", changedAt: 1708100000000 }
  ]
}
```

**Migration:** on load, any task missing `dueHistory` gets `dueHistory = []` so old data stays compatible.

## Architecture
The app uses a **render-on-state-change** pattern (no virtual DOM):

1. Mutate state (`tasks` array, `currentFilter`, `editingDueId`, `expandedHistoryId`)
2. Call `saveTasks()` to persist
3. Call `render()` to redraw the full list from scratch

There is no partial DOM update — `render()` always clears and rebuilds `#task-list`.

## Key functions

| Function | Purpose |
|---|---|
| `render()` | Clears and redraws the task list; auto-focuses inline date input when open |
| `saveTasks()` | Serialises `tasks` to localStorage |
| `addTask()` | Reads inputs, pushes new task, saves, renders |
| `toggleTask(id)` | Flips `task.done`, saves, renders |
| `deleteTask(id)` | Filters out task by id, saves, renders |
| `updateDueDate(id, newDate)` | Pushes old date to `dueHistory` (if non-null), sets new date, saves, renders |
| `formatDue(due, done)` | Returns a `<span class="due-date">` HTML string; computes overdue in local time |
| `escapeHtml(str)` | Sanitises user text before injecting into innerHTML |

## UI / CSS conventions
- **Colour palette:** primary `#4a4e69`, dark `#22223b`, background `#f0f2f5`, text `#1a1a2e`
- **Border radius:** `8px` for inputs/buttons, `99px` for pill badges
- **Transitions:** `0.2s` for most interactions, `0.15s` for small pill buttons
- **Spacing:** `rem` units throughout; no `px` except borders and fixed icon sizes
- **Layout:** `.task-item` is a column flex container; `.task-row` is the horizontal row inside it

## Event handling
All task-row interactions use **event delegation** on `#task-list` (one listener, not one per button). Three separate listeners cover different event types:

- `click` — checkmark toggle, delete, open due-date editor, toggle history trail
- `change` — commit a new due date from the inline `<input type="date">`
- `focusout` — cancel editing if the date picker is dismissed without a selection

## State variables

| Variable | Type | Purpose |
|---|---|---|
| `tasks` | `Array` | Source of truth for all task data |
| `currentFilter` | `"all" \| "active" \| "completed"` | Which tasks are visible |
| `editingDueId` | `number \| null` | Task currently showing inline date input |
| `expandedHistoryId` | `number \| null` | Task whose history trail is expanded |

## Coding conventions
- **No arrow functions** — `function` keyword used throughout for readability
- **`escapeHtml()` on all user content** injected via `innerHTML`
- **Dates as local time** — always append `T00:00` when parsing YYYY-MM-DD strings to avoid timezone shifts
- **`null` for absent dates** — never store empty string `""` in `task.due`
- **Comments** explain the *why*, not just the *what*; section headers use `// ────` dividers
- **No premature abstractions** — keep helpers flat and purpose-specific

## Adding a new feature checklist
1. Update the data model (add field with a default for migration)
2. Add migration in the load block (`tasks.forEach(...)`)
3. Update `render()` to reflect the new UI
4. Add any new state variables near the top of the script
5. Add event delegation cases to the existing listeners (prefer extending existing ones over adding new `addEventListener` calls)
6. Commit to git
