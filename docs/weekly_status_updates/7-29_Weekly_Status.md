# 7-29_WEEKLY_STATUS.md

## Weekly Status Report

**Project:** JGT Finance  
**Team Number:** 4  
**Team Name:** JGT Finance

---

## Reporting Period

**Week:** 10  
**Meeting Held:** Yes  
**Meeting Date:** July 29th, 2026  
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

This week the team focused on completing the budget page integration, Render deployment with PostgreSQL, UI improvements, and additional auth features.

Key accomplishments include:

- Deployed application to Render with PostgreSQL as the production database
- Completed budget page with progress bar cards, month filter, and over-budget alerts
- Added home page for unauthenticated users with login/register call-to-action
- Added auto-redirect to dashboard for authenticated users visiting the home page
- Implemented change password page with full validation
- Added forgot password stub directing users to contact an admin
- Improved UI: date picker opens on full box click, cancel edit buttons styled correctly, edit/delete buttons styled with btn-secondary and btn-danger
- Updated seed data to three months of transactions (June, July, August) with August budgets

---

## Completed Tasks

- Render web service deployment with PostgreSQL database
- Budget progress bar cards with month filter and over-budget visual alerts
- Home page with tagline and login/register buttons
- Auto-redirect to dashboard for logged-in users
- Change password route and page with current password verification
- Forgot password stub page
- `[hidden]` CSS override to fix btn class conflict with hidden attribute
- Date and month input full-box click to open calendar picker
- Seed script updated to August 2026 with Healthcare intentionally over budget for demo
- `fetchJSON` utility added to budgets.js replacing raw fetch calls

---

## Planned Tasks for Next Week

- Final testing pass across all pages and API routes
- Presentation preparation and demo rehearsal
- Final report drafting
- Run seed script on Render production database before demo
- Merge all remaining feature branches to main

---

## Blockers and Issues

- Free-tier Render PostgreSQL database expires September 2, 2026 — noted as a known limitation
- Merge conflicts on `routes.py` and `budgets.js` from parallel branches resolved during integration

---

## Risks and Mitigation

**Identified Risk:** Demo relies on Render free tier which spins down after inactivity — first request may be slow.

- _Mitigation:_ Load the site before the demo begins to wake the instance. Seed data script ready to run on production database if reset is needed.

---

## Individual Contributions This Week

- **Daniel Huyer:** Render deployment, home page, change password/forgot password routes and templates, UI improvements (date picker, hidden button fix, button styles), seed data update, merge conflict resolution.
- **Kevin Bell:** Transaction history integration fixes, category filter improvements.
- **Bri Rowe:** Budget page frontend integration, progress bar card implementation.
- **Alejandro Banuelos Vielmas:** Budget page backend improvements, spending calculation refinement.

---

## Notes

This file will be updated weekly as the project progresses.  
Earlier weekly entries may be retained below or moved to an archive directory if the file grows large.