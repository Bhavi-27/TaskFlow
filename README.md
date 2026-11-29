# TaskFlow
A project management app inspired by Trello and Jira. Create projects, organize tasks on a Kanban board, track progress, and see your team's workload at a glance.

TaskFlow is currently frontend only. It runs on realistic sample data and a simulated API, and is structured so a Node.js, Express and PostgreSQL backend can be added later without rewriting the UI.

Features

Dashboard

Summary cards for total projects, total tasks, completed tasks and overdue tasks
Task completion percentage with a status chart
Recent projects, tasks due in the next 7 days, and a recent activity feed
Quick actions to create a project or task

Projects

Grid and list views
Search by name and filter by status
Create, edit and delete projects (with a confirmation dialog)
Cards show description, progress, task count and members

Project details

Overview, Board and List tabs
Progress, members, task summary and project actions

Kanban board

To Do, In Progress and Done columns
Drag and drop tasks between columns, or change status from a dropdown (works on touch screens and with a keyboard)
Create, edit and delete tasks
Shows priority, assignee, due date and labels
Search, and filter by priority and assignee

Task list

Search by title, filter by project, status, priority and assignee
Sort by due date, priority or newest
Mark tasks complete with a checkbox
Overdue tasks are highlighted
Helpful empty states when nothing matches

Task and project forms

One reusable form for creating and editing
Required title, whitespace trimming, length limits and clear error messages

Team

Member cards with initials, name, email and role
Assigned and open task counts
Search by name or email, filter by role

Quality details

Responsive layout for desktop, tablet and mobile, with a slide-in sidebar on small screens
Loading, empty and error states
Consistent design tokens (colors, spacing, radius, shadows) in CSS variables
Keyboard-friendly: visible focus rings, Escape closes dialogs, labelled controls
