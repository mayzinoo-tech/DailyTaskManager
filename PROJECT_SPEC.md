# Daily Task Manager — Project Spec

## Purpose
Provide a simple personal task list that works directly in a web browser without an account or external service.

## Users and use
A person can enter tasks, assign a category, mark work complete, and remove tasks. The app should remain easy to use on desktop and mobile screens.

## Features
- Add a task by entering text and submitting with the Add task button or Enter.
- Assign one category when adding a task: Work, Personal, Shopping, or Other.
- Mark tasks complete or incomplete. Completed task text uses strikethrough styling.
- Delete a task.
- Show a total task count and an automatically updated count of tasks remaining.
- Toggle between showing all tasks and hiding completed tasks. Filtering must not remove tasks from saved data.
- Keep tasks between visits with browser local storage.

## Interface requirements
- Show all tasks in a clean, responsive list of cards.
- Keep the title, task counter, form, categories, and filter clear and usable on small screens.
- Provide touch friendly controls and visible keyboard focus states.
- Use an empty state when there are no visible tasks.

## Technical constraints
- Frontend only: plain HTML, CSS, and JavaScript in `index.html`.
- No login, accounts, remote APIs, database, build tool, or runtime dependency.
- Store task records in local storage on the visitor's device. Each browser has its own task list.
- Tasks have an id, text, category, and completion state.
