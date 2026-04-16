# Frontend Wizards — HNG Internship: Todo Card

This project contains the Stage 0 and Stage 1A Todo Card components. All built with semantic HTML, vanilla CSS, and vanilla JS. No frameworks, no build step.

---

## Live Demos

| Task                          | URL                                                             |
| ----------------------------- | --------------------------------------------------------------- |
| Stage 0 — Todo Card           | `https://klassicng.github.io/task-component/`                   |
| Stage 1A — Advanced Todo Card | `https://klassicng.github.io/task-component/stage-1/todo-card/` |

_(Replace `your-username` after deploying)_

---

## Stage 0 — Todo Card

Basic todo card with all required `data-testid` attributes, semantic HTML, accessibility, and responsiveness.

**Features:** Status badge, priority badge, due date, time remaining (updates every 60s), checkbox completion toggle, Edit/Delete buttons, tag chips.

**data-testid reference:** `test-todo-card`, `test-todo-title`, `test-todo-description`, `test-todo-priority`, `test-todo-due-date`, `test-todo-time-remaining`, `test-todo-status`, `test-todo-complete-toggle`, `test-todo-tags`, `test-todo-tag-work`, `test-todo-tag-urgent`, `test-todo-edit-button`, `test-todo-delete-button`

---

## Stage 1A — Advanced Todo Card

All Stage 0 testids still present, plus the following enhancements.

### What changed from Stage 0

**Edit mode** — clicking Edit reveals an inline form with inputs for title, description, priority, and due date. Save commits changes; Cancel restores the previous state. Focus returns to the Edit button on close.

**Status control** — a `<select>` dropdown replaces the static status badge interaction. Checkbox, status badge, and status control all stay in sync bidirectionally.

**Priority indicator** — a 4px left border bar on the card body changes color (`red` / `amber` / `green`) based on the current priority level.

**Expand / collapse** — descriptions over 120 characters are collapsed by default. An accessible toggle reveals the full text, with `aria-expanded` and `aria-controls` wired correctly.

**Overdue indicator** — a pulsing red banner appears automatically when the due date has passed. Disappears when status is set to "Done".

**Granular time remaining** — now shows minutes (`Due in 45 min`), hours (`Due in 3 hours`), or days. Updates every 30 seconds. Freezes to "Completed" when status is Done.

### New data-testids

| Element                | data-testid                        |
| ---------------------- | ---------------------------------- |
| Edit form container    | `test-todo-edit-form`              |
| Title input            | `test-todo-edit-title-input`       |
| Description textarea   | `test-todo-edit-description-input` |
| Priority select        | `test-todo-edit-priority-select`   |
| Due date input         | `test-todo-edit-due-date-input`    |
| Save button            | `test-todo-save-button`            |
| Cancel button          | `test-todo-cancel-button`          |
| Status dropdown        | `test-todo-status-control`         |
| Priority indicator bar | `test-todo-priority-indicator`     |
| Expand/collapse toggle | `test-todo-expand-toggle`          |
| Collapsible container  | `test-todo-collapsible-section`    |
| Overdue banner         | `test-todo-overdue-indicator`      |

### Keyboard flow

`Tab` → Checkbox → Status control → Expand toggle → Edit → Delete

In edit mode: Title input → Description → Priority select → Due date → Save → Cancel

### Design decisions

- State is managed in a single `state` object; all UI updates go through `renderAll()` or targeted helpers to keep the display in sync
- Edit mode uses CSS class toggling (`editing`) on the card inner wrapper — no display manipulation in JS
- Bidirectional sync between checkbox and status control is handled in each listener by calling `applyStatus(state.status)` which updates all three elements at once

### Known limitations

- Focus trapping inside edit mode is not implemented (listed as optional in spec)
- No persistence — refreshing the page resets to the initial hardcoded values

---

## Running locally

No build step needed. Open the `index.html` directly in a browser:

```bash
# Option 1 — just open it
open index.html

# Option 2 — serve with Python (avoids any CORS issues)
python -m http.server 8080
# then visit http://localhost:8080

```

Tech stack
HTML5 (semantic elements: article, section, nav, figure, time, header)

CSS3 (custom properties, flexbox, grid, transitions, media queries)

Vanilla JS (ES6+, no dependencies)

Fraunces — display serif

IBM Plex Mono — monospace metadata

DM Sans — body / UI

License
MIT
