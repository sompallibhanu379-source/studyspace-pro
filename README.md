# StudySpace Pro

**Plan your learning. Focus on what matters. Make progress every day.**

StudySpace Pro is a responsive personal study and productivity workspace for students. It brings task management, project planning, study schedules and focus tools together in one web application.

## Live demo

**[Launch StudySpace Pro](https://imaginative-crepe-0838cb.netlify.app)**

Create an account or sign in to access your personal workspace. Email confirmation may be required.

## Features

| Feature | Description |
| --- | --- |
| Dashboard | View total, completed, in-progress and overdue tasks, overall completion and upcoming deadlines. |
| Task management | Create, edit, delete, search, sort and filter tasks; assign priorities, subjects, due dates and statuses. |
| Subtasks | Break larger tasks into smaller steps using parent tasks. |
| Projects | Organize assignments, exams and learning goals with deadlines, statuses and progress indicators. |
| Calendar | Browse monthly deadlines and add tasks for selected dates. |
| Daily planner | Schedule study blocks with start and end times, subjects and notes. |
| Focus timer | Use 25-minute focus sessions, 5-minute short breaks, 15-minute long breaks or custom focus durations from 1 to 180 minutes. |
| Subjects | Manage study subjects and track task distribution. |
| Analytics | Review completion rates, recent tasks, active projects and focus-session counts. |
| Account management | Email/password signup, sign-in, sign-out and password recovery through Supabase Auth. |
| CSV export | Download a backup of your tasks. |
| Responsive interface | Desktop sidebar, mobile navigation and a charcoal, warm ivory and muted olive color theme. |

## Technology stack

- **Frontend:** HTML5, CSS3 and vanilla JavaScript
- **Backend and database:** Supabase (PostgreSQL)
- **Authentication:** Supabase Auth
- **Hosting:** Netlify
- **Version control:** GitHub

## Architecture

```mermaid
flowchart LR
    G[GitHub repository] -->|Deployment| N[Netlify]
    U[Student browser] --> N
    U <-->|Supabase JS SDK| S[Supabase Auth and PostgreSQL]
```

The application runs in the browser and communicates directly with Supabase using its JavaScript SDK. No separate application server or frontend build step is required.

## Project structure

```text
studyspace-pro/
├── index.html    # Application markup, styles and JavaScript
└── README.md     # Project documentation
```

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/sompallibhanu379-source/studyspace-pro.git
   cd studyspace-pro
   ```
2. For an independent installation, create your own Supabase project and configure authentication.
3. Provision the database tables required by the application: `tasks`, `projects`, `subjects`, `daily_schedule` and `study_sessions`, including the columns and relationships used in `index.html`.
4. Enable Row Level Security and configure ownership policies for authenticated users on all user-data tables.
5. Replace the Supabase URL and publishable key in `index.html` with those of your own project.
6. Serve the folder locally, for example:
   ```bash
   python -m http.server 8000
   ```
7. Open http://localhost:8000 in your browser.

The database schema and migrations are not currently included in this repository, so cloning alone does not provision an independent backend.

## Deploying to Netlify

Connect the repository to Netlify with the following settings:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Base directory | Leave empty |
| Build command | Leave empty |
| Publish directory | `.` |

With continuous deployment enabled, pushes to the production branch trigger new deployments. Configure the Supabase Auth site URL and allowed redirect URLs to match your deployment.

## Security and privacy

The frontend uses a browser-safe Supabase publishable key. Never commit a secret key, service-role key, database password or SMTP credentials. User-data isolation depends on correctly configured and tested Row Level Security policies. Configure production email delivery and appropriate authentication rate limits before inviting a large number of users.

## Future improvements

- Improved mobile navigation and accessibility
- More detailed study analytics and progress reports
- Study reminders and notifications
- Database migrations and automated tests
- Progressive Web App support

These are potential improvements, not currently implemented features.

## Feedback and contributions

Suggestions and bug reports are welcome through [GitHub Issues](https://github.com/sompallibhanu379-source/studyspace-pro/issues). Please avoid including personal information or credentials in reports.

## License

No license has been specified for this repository.

---

**StudySpace Pro — Your personal learning space.**

[Live demo](https://imaginative-crepe-0838cb.netlify.app) · [GitHub repository](https://github.com/sompallibhanu379-source/studyspace-pro)
