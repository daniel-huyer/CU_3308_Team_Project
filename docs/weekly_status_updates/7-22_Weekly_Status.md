# 7-22_WEEKLY_STATUS.md

## Weekly Status Report

**Project:** JGT Finance  
**Team Number:** 4  
**Team Name:** JGT Finance

---

## Reporting Period

**Week:** 9  
**Meeting Held:** Yes  
**Meeting Date:** July 22nd, 2026  
**Meeting Duration:** 30 minutes  
**Meeting Format:** Microsoft Teams

---

## Overview

This document captures the **weekly status** of the JGT Finance project for the specified reporting period.  
It is intended to provide a concise snapshot of progress, plans, and risks, and will be updated weekly throughout the project.

This weekly status format is designed to:

- Track ongoing progress over time
- Surface risks and blockers early
- Provide accountability for individual contributions
- Supplement the project management tool used by the team

---

## Project Management Snapshot

The team is using a shared **GitHub Projects Board** to manage tasks and sprint progress.  
At the time of this report:

- Columns include: Todo, In Progress, Done, Backlog
- Tasks are assigned to individual team members
- Due dates and priorities are tracked per task

---

## Progress Since Last Week

This week the team focused on completing core authentication features, building out the transaction and budget API routes, and connecting the frontend pages to the backend.

Key accomplishments include:

- Completed user registration with automatic default category seeding
- Completed user login, logout, and session management using Flask-Login
- Built full CRUD API routes for transactions (GET, POST, PUT, DELETE) with filter support
- Built budget API routes including server-side spent/remaining amount calculation
- Connected the transactions page frontend to the backend API
- Integrated Flask-Login's `@login_required` decorator on all protected routes
- Implemented role-based access control with admin and user roles

---

## Completed Tasks

- User registration route with default category seeding on signup
- User login and logout routes with Flask-Login session management
- Transaction API: list with filters, create, update, delete
- Budget API: list with spending calculation, create, update
- Category API: list and create
- Dashboard summary API returning total income, expenses, and balance
- `@login_required` protection applied to all authenticated routes
- Admin/users page restricted to admin role
- Role column added to User model with migration applied

---

## Planned Tasks for Next Week

- Complete frontend integration for budget page
- Build and connect the dashboard page to the summary API
- Add change password and forgot password pages
- Add home page for unauthenticated users
- Begin UI polish and CSS refinement

---

## Blockers and Issues

- Merge conflicts encountered between parallel feature branches on `routes.py` — resolved through coordinated pull request sequencing
- JavaScript fetch calls on csel.io required `credentials: "include"` and an `API_BASE` variable passed from Jinja2 to handle the JupyterHub proxy — resolved after debugging session

---

## Risks and Mitigation

**Identified Risk:** Frontend-backend integration gaps when JS fetch calls don't match route URLs through the csel.io proxy.

- _Mitigation:_ Standardized all fetch calls to use `API_BASE` derived from `url_for()` in Jinja2, and added `credentials: "include"` to all requests to maintain session state through the proxy.

---

## Individual Contributions This Week

- **Daniel Huyer:** Authentication routes (login, logout, register with category seeding), Flask-Login integration, role-based access control, admin page, frontend-backend integration debugging, `API_BASE` proxy fix.
- **Kevin Bell:** Transaction API routes (CRUD with filters), category API routes.
- **Bri Rowe:** Budget page frontend development, budget API integration.
- **Alejandro Banuelos Vielmas:** Budget API routes with server-side spending calculation, dashboard summary API.

---

## Notes

This file will be updated weekly as the project progresses.  
Earlier weekly entries may be retained below or moved to an archive directory if the file grows large.