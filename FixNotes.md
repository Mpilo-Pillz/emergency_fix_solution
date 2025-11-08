Reporter: sarah_dev_2024
Priority: High

Problem

Users could add tasks, the counter increased, but the task did not appear visually.
This happened when the Completed filter was active — new tasks are active/uncompleted, so the filter hid them.

Fix

Inside addTask(), if the user is currently on the "completed" filter, automatically switch to "all" before rendering.

```
if (currentFilter === "completed") {
  setFilter("all");
}
```
Newly added tasks always appear immediately, regardless of the current filter.

Issue #2 — Filter buttons didn't actually filter

Reporter: mike_productivity
Priority: Medium

Problem

Clicking the filters visually highlighted them, but the task list never changed.
The function setFilter() updated the filter state but did not re-render the tasks.

Fix

Add missing calls inside setFilter():

```
renderTasks();
updateTaskCount();
```

Result

All shows all tasks

Active shows only uncompleted tasks

Completed shows only completed tasks

Reporter: jenny_organizer
Priority: High

Problem

loadTasks() loads data using a setTimeout(..., 0) legacy hack.
initApp() rendered the UI before the tasks finished loading, causing:

Empty list

Correct task counter

Tasks randomly appearing only after a second refresh

Fix

Delay the initial render so it runs after the tasks are loaded:
```
setTimeout(() => {
  renderTasks();
  updateTaskCount();
}, 0);
```