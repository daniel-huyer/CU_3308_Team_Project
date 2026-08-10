# JGT Finance Final Report

## Final Report Submission

## Project Title
JGT Finance — Personal Finance Dashboard

## Team Members

| Name | GitHub | Email |
|---|---|---|
| Daniel Huyer | daniel-huyer | Daniel.Huyer@colorado.edu |
| Kevin Bell | kelenosi | Kevin.Bell-3@colorado.edu |
| Bri Rowe | brro5166 | Bri.Rowe@colorado.edu |
| Alejandro Banuelos Vielmas | Abanuelo22 | Alex.BanuelosVielmas@colorado.edu |

## Required Links

- **Project Tracker:** [GitHub Projects Board](https://github.com/users/daniel-huyer/projects/1/views/1)
- **Version Control Repository:** [GitHub Repository](https://github.com/daniel-huyer/CU_3308_Team_Project)
- **5-Minute Customer Demo Video:** [Demo Video](https://drive.google.com/file/d/1pJxdUvv25QP0-8I7W-QJihfQwv5VeXTc/view?usp=sharing)
- **Public Deployment Site:** [https://cu-3308-team-project.onrender.com](https://cu-3308-team-project.onrender.com)

## Repository Readiness

All team members have verified that their latest work is pushed to the remote repository.

The repository contains the following required files and assets:

- README.md
- WEEKLY_STATUS.md (weekly updates in docs/weekly_status_updates/)
- PAGE_TESTING.md (docs/milestones/)
- SQL_TESTING.md (docs/milestones/)
- FINAL_REPORT.md
- Project presentation files from the Presentation Milestone (docs/final-submission/)
- Video of demo (docs/final-submission/)
- Source code (frontend and backend)
- Test cases (unit and integration)
- Source documentation (docs/RUN_SETUP.md, docs/SEED_INFO.md, docs/architecture.md)
- Seed script for demo data population (seed.py)

---

## Final Status Report

### What We Completed

**Infrastructure and Deployment**
- Flask application using the application factory pattern with blueprint-based routing
- PostgreSQL database deployed on Render with Flask-SQLAlchemy and Flask-Migrate for schema management
- Dual deployment support: csel.io JupyterHub (with proxy middleware) and Render (production)
- Role-based access control (admin and user roles)
- Seed script populating three months of realistic demo data

**Authentication**
- User registration with automatic default category seeding per user
- Login and logout with Flask-Login session management
- Change password with current password verification and length validation
- Forgot password stub directing users to contact an admin
- Redirect to dashboard for authenticated users visiting the home page

**Database Models**
- User (with role, password hashing via Werkzeug)
- Category (per-user, income and expense types)
- Transaction (linked to user and category, with date, amount, type, and note)
- Budget (monthly limit per category, with unique constraint preventing duplicates)

**Transaction Management**
- Add, edit, and delete transactions via a single dynamic form
- Category dropdown populated from the user's own categories
- Full filter support: keyword search, type, category, start date, end date
- Transaction history table with date, description, category, type, amount, and actions
- Edit pre-fills the form and switches to update mode with cancel support

**Budget Management**
- Set monthly budget limits per expense category
- Budget list table showing limit, spent, and remaining amounts calculated server-side
- Progress bar cards filtered by month with over-budget alerts highlighted in red
- Edit existing budget limits inline
- Month filter dropdown for viewing budgets across different months

**Dashboard**
- Summary of total income, total expenses, and net balance via API
- Authenticated-only access with redirect to login for unauthenticated users

**UI and UX**
- Dark theme with consistent CSS design system (custom properties, card components, button variants)
- Responsive navbar with conditional links based on authentication state
- Date and month inputs open calendar picker on full box click
- Cancel edit buttons styled and hidden until edit mode is triggered
- Home page with tagline and login/register call-to-action buttons

**Testing**
- pytest test suite with conftest.py fixtures
- Unit tests for models (User, Category, Transaction, Budget)
- Integration tests for authentication routes (register, login, logout)
- Integration tests for transaction and budget API routes

---

### What We Were in the Middle of Implementing

- Dashboard charts visualizing spending by category and income vs. expenses over time (Chart.js integration was planned but not completed within the semester timeline)
- Admin panel enhancements beyond the current user list view

---

### What We Had Planned for the Future

- Mobile-friendly interface with responsive layout optimizations
- Email notifications for budget alerts and bill reminders
- Savings goals with progress tracking
- Recurring transaction templates (e.g. auto-fill monthly rent)
- Bill reminders and due date tracking
- Adaptive authentication: soft throttling with exponential backoff on failed logins, MFA triggers for suspicious login patterns, and contextual blocks for new device/location combinations
- Remediation of the user enumeration vulnerability in the current login and register routes
- Export transactions to CSV
- Multi-currency support

---

### Known Problems and Limitations

- No major bugs affecting existing functionality were present at the time of final submission.
- The forgot password flow is a stub — password resets require contacting an admin directly. A self-service reset flow with email verification was not implemented due to the lack of an email server in the course environment.
- The dashboard summary currently shows all-time totals rather than month-scoped totals. Month filtering on the dashboard was planned but not completed.
- Free-tier Render instances spin down after inactivity — the first request after idle may be slow as the service wakes up.
- The PostgreSQL free-tier database on Render expires September 2, 2026.
- Login and register routes currently expose whether a username or email already exists, which is a user enumeration vulnerability. This was identified and documented as a future security backlog item.

**Major Challenges Encountered During Development**
- Learning and applying Agile/Scrum workflow for the first time as a team
- Resolving merge conflicts across parallel feature branches
- Configuring Flask to run correctly on csel.io's JupyterHub proxy environment (required custom WSGI middleware and a non-standard entry point pattern)
- Connecting frontend JavaScript fetch calls to Flask API routes through the csel.io proxy (required passing `API_BASE` from Jinja2 to JavaScript and adding `credentials: "include"` to all fetch calls)
- Frontend and backend integration across multiple feature branches developed in parallel
- Coordinating development across different schedules and time zones within a compressed semester timeline

---

## System Overview

JGT Finance uses a standard three-tier web architecture:

- **Frontend:** HTML, CSS, JavaScript (vanilla), Jinja2 templating
- **Backend:** Python with Flask (application factory pattern, blueprint routing)
- **Database:** PostgreSQL (production via Render), SQLite (local development)
- **ORM:** Flask-SQLAlchemy with Flask-Migrate for schema versioning
- **Authentication:** Flask-Login with Werkzeug password hashing
- **Deployment:** Render (production), csel.io JupyterHub (development/demo)

The system was designed around Flask blueprints to separate authentication logic from main application routes, with a shared SQLAlchemy instance to avoid circular imports. All API routes return JSON and are protected with `@login_required`. JavaScript fetch calls communicate with the API using `credentials: "include"` to maintain session state through the proxy layer.

---

## Pages That Access Database Information

| Page | Models Accessed |
|---|---|
| Home (`/`) | None (public landing page) |
| Login (`/login`) | User |
| Register (`/register`) | User, Category |
| Dashboard (`/dashboard`) | Transaction (aggregated via `/api/dashboard`) |
| Transactions (`/transactions`) | Transaction, Category |
| Budgets (`/budgets`) | Budget, Category, Transaction |
| Change Password (`/change-password`) | User |
| Admin Users (`/admin/users`) | User |

---

## Reflection

Building JGT Finance gave our team firsthand experience with the full software development lifecycle — from planning and design through implementation, testing, deployment, and presentation.

**What We Learned**

- Agile Workflow
- GitHub collaboration
- Flask application architecture
- Team communication
- Software testing
- Full-stack integration

**What Worked Well**

- Weekly communication and clear issue assignments kept work from stacking up at the end
- Pull request reviews with 2 required approvals caught bugs and kept everyone informed of changes outside their own work
- Branch-based development with a protected main branch meant main was always in a working state

**What Didn't Work**

- Time constraints within the semester meant some planned features (dashboard charts, email notifications) were cut
- Varying levels of experience across the team meant some members moved faster than others, creating uneven workload distribution at times
- Team member availability was sometimes difficult to coordinate given different schedules

**If We Did It Again**

- More frequent communication, particularly email updates between meetings, would have caught blockers earlier
- Greater time commitment from all members early in the project would have reduced end-of-semester pressure
- Sharing knowledge more deliberately — pairing on features outside each person's comfort zone — would have helped everyone build broader skills and reduced single points of failure on specific parts of the stack