# Changes - FocusForge Dashboard Refactor

## Refactoring Overview
The `DashboardPage.jsx` was originally a "God Component" (180+ lines) handling all layout, sub-section logic, and state management in one file. I have refactored it into a clean, maintainable architecture by extracting logical sections into independent components.

## Component Architecture

### Shared Components (`src/components/shared/`)
*Reusable components that are context-free and can be used anywhere in the app.*

1. **`StatCard.jsx`**
   - **Responsibility**: Renders a single metric card with a label, value, and optional progress bar/subtext.
   - **Props**: `label`, `value`, `subtext`, `color`, `progress`.
   - **Placement**: Placed in `shared/` because any page needing to show a metric card can reuse this.

2. **`TaskItem.jsx`**
   - **Responsibility**: Renders a single task row with toggle and delete buttons.
   - **Props**: `task` (object), `onToggle` (function), `onDelete` (function).
   - **Placement**: Placed in `shared/` as task items are often needed on multiple pages (Dashboard, Project View, Mobile View).

### Dashboard-Specific Components (`src/components/dashboard/`)
*Components purpose-built for the Dashboard layout.*

1. **`DashboardHeader.jsx`**
   - **Responsibility**: Renders the top navigation bar with the logo and user profile.
   - **Placement**: `dashboard/` as it contains page-specific greeting and logo layout.

2. **`StatsRow.jsx`**
   - **Responsibility**: Composes four `StatCard` components to show the task overview.
   - **Props**: `totalCount`, `completedCount`, `progressPercent`.
   - **Placement**: `dashboard/` as this specific layout of four cards is unique to the dashboard.

3. **`AddTaskInput.jsx`**
   - **Responsibility**: Renders the form to add a new task.
   - **Props**: `newTask`, `setNewTask`, `onAddTask`.
   - **Placement**: `dashboard/` as it's the primary entry point for tasks on this page.

4. **`TaskFilterBar.jsx`**
   - **Responsibility**: Manages the UI for filtering by status (All, Active, Completed) and searching by text.
   - **Props**: `filter`, `setFilter`, `searchQuery`, `setSearchQuery`.
   - **Placement**: `dashboard/`.

5. **`TaskList.jsx`**
   - **Responsibility**: Renders the list of tasks or an empty state message.
   - **Props**: `tasks` (array), `onToggle`, `onDelete`.
   - **Placement**: `dashboard/`.

## Architectural Decisions
- **State Ownership**: `DashboardPage.jsx` remains the "Source of Truth" for state. It handles the logic for adding, toggling, and deleting tasks, while children are "Presentational Components".
- **Props as Contracts**: Components only receive the specific props they need. For example, `StatCard` doesn't know it's displaying "Total Tasks"; it just knows it has a label and a value.
- **Maintainability**: The JSX in `DashboardPage.jsx` is now under 50 lines and reads like a "Table of Contents", making it easy for any developer to find specific sections.

## Future Scalability
If the app were 10x larger, I would:
- Introduce **React Context** or a state management library (Zustand/Redux) to avoid prop drilling.
- Use **CSS Modules** or **Styled Components** to prevent style leakage.
- Add **Unit Tests** for shared components in isolation.
- Implement a **Design System** for the shared components.

## Deployment
- Live URL: [Your Deployment URL Here]
