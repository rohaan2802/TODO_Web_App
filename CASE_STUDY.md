# To-Do App · Project Case Study

**Project:** [Advanced Responsive To-Do App](README.md)  
**Author:** Rohaan Arshad  
**Stack:** HTML, CSS, vanilla JavaScript, browser `localStorage`

## The problem

A basic to-do list shows tasks, but it gives little help with deciding what to do next. This project explores a more complete personal workflow: capture work, assign urgency and a due time, move it through a board, narrow the visible list, and review progress. It is a front-end portfolio project rather than a cloud task service.

## What the app does

The single-page interface combines a task composer, a searchable list, a three-stage board, summary metrics, and focus mode. A new visitor sees 15 seeded tasks so the different states are visible without setup. Tasks can include a category, priority, due date and time, recurrence, and subtasks.

The main flows are:

1. Add or edit a task, then see the list, board, counts, and insights update.
2. Move work between **Backlog**, **In Progress**, and **Done** by dragging a board card.
3. Search, sort, or filter tasks without deleting underlying data.
4. Complete a one-time task, or complete a recurring occurrence and advance its due date.
5. Export tasks as JSON or CSV, and import a backup into the browser.

See the [15 saved interface captures](README.md#screenshots) for the dashboard, filters, board, recurrence, confirmation dialogs, and phone layout.

## How it works

| Part | Implementation | User-facing result |
|------|----------------|--------------------|
| Task state | `state.todos` in [script.js](script.js) | One list drives the task cards, board, counters, and insights |
| Persistence | `JSON.stringify` under `todoAppTasks_v3` in `localStorage` | Tasks restore when the same browser returns |
| Rendering | `renderTodos()` and `renderBoard()` | List and board reflect the same task state |
| Recurrence | `addRecurrence()` and `toggleTodo()` | Daily, weekly, or monthly tasks move to the next occurrence |
| Reminders | Browser timers for future reminder times | A toast appears while the page remains open |
| Portability | JSON and CSV import/export | A user can make a local backup or move tasks manually |
| Publishing | [.github/workflows/deploy-pages.yml](.github/workflows/deploy-pages.yml) | GitHub Pages serves the static files |

The source is intentionally small: [index.html](index.html) defines the page and controls, [style.css](style.css) handles responsive presentation, and [script.js](script.js) owns task behavior. The [README](README.md#project-structure) maps the remaining files.

## Key design decisions

### Make the demo useful on first load

`loadTodos()` restores saved tasks when they exist. Otherwise, it seeds 15 example tasks covering priorities, recurrence, due states, subtasks, and board stages. This gives reviewers meaningful data immediately. Clearing site storage returns the app to that seeded state.

### Keep one source of task truth

Task actions update the in-memory array, call `saveTodos()`, and re-render the interface. Board movement, checkboxes, filters, counters, and analytics therefore use the same underlying records. The task schema is normalized on load and import so older or incomplete records receive safe defaults.

### Treat recurrence as another occurrence

For a one-time task, checking it marks it done. For a daily, weekly, or monthly task, checking it keeps the task active, moves it back to Backlog, and advances its due date and reminder. Monthly advancement clamps the day to the end of the destination month, avoiding invalid dates such as February 31.

### Make data movement explicit

JSON preserves the complete task structure, including subtasks. CSV is useful for spreadsheet viewing. Import replaces the current task list, so exporting a backup first is the safe workflow. The UI asks for confirmation before deletion, editing, and clearing completed tasks.

## A short demo path

1. Open the [live app](https://rohaan2802.github.io/TODO_Web_App/) and inspect the seeded dashboard.
2. Add a high-priority task with a due date and time. Watch the counts and board update.
3. Move that task to **In Progress**, then use search or the **High Priority** filter to find it.
4. Check a seeded weekly task and observe its next due date. Compare it with a one-time task that moves to **Done**.
5. Export JSON before trying an import or clearing browser data.

## Verification and boundaries

The repository includes 15 saved UI screenshots. `node --check script.js` checks JavaScript syntax, and the [README verification section](README.md#verification) gives a browser walkthrough. These are evidence of the implementation and its presentation; they are not a claim of a full automated cross-browser test suite.

Task data lives only in the current browser profile and origin. **Demo Sync** saves workspace metadata locally; it does not connect to a server. Reminders need the page open and can be delayed by browser timer throttling. There is no account system, shared workspace, or cloud recovery. These limits keep the demo easy to run while making the storage and deployment tradeoffs clear.
