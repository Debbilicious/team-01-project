# Study Planner — Team 01 (CSE 325)

Study Planner is a Blazor Server web application that helps online students organize courses and assignments. Students can register, sign in, manage their own courses, add assignments with due dates and priorities, mark work complete, and review overdue or upcoming work on the dashboard.

## Team members

- Deborah Ndoka Okolocha
- Cynthia Moyo
- Eseoghene Jacob Gbunoghene
- Heewoong Kim

## Main features

- User registration, login and logout.
- Private, per-user course records.
- Add, edit and delete courses.
- Add, edit and delete assignments.
- Assignment due dates, priorities and optional notes.
- Mark assignments complete or not complete.
- Filter assignments by course, priority and status.
- Sort assignments by due date, priority, title or course.
- Dashboard summaries for courses, overdue work and assignments due this week.
- Responsive layouts for phones, tablets and desktop screens.

## Requirements

- Windows, macOS or Linux.
- The .NET 8 SDK. The repository's `global.json` requests SDK 8.0.100 and allows feature-band roll-forward; an installed compatible .NET 8 SDK such as 8.0.129 works with this project.
- An internet connection for the initial NuGet package restore.

Download the .NET 8 SDK from [Microsoft's .NET downloads](https://dotnet.microsoft.com/download/dotnet/8.0). Install the **SDK**, not only the runtime.

## Apply this update to an existing Git clone

If you already cloned this project, stop the running app with `Ctrl+C` and make a backup copy of your repository folder first. Extract this ZIP directly into the existing repository root and allow Windows to merge folders and replace matching source files. This package intentionally does not contain `.git`, so your existing Git history and remotes remain in place. It also does not contain your local `StudyPlanner/Data/app.db`, so an existing local test database is not overwritten.

For the folder used during development in this task, the repository root is:

```text
C:\Users\HSEF 2026\source\repos\w05\team-01-project\team-01-project
```

After extraction, the `StudyPlanner` folder, `global.json`, `README.md`, and `RUN-STUDYPLANNER.bat` should be directly inside that repository root.

## Quick start on Windows

1. Extract the repository ZIP to a folder you can write to.
2. Make sure the .NET 8 SDK is installed.
3. Double-click `RUN-STUDYPLANNER.bat` in the extracted repository folder.
4. The script changes into `StudyPlanner`, restores NuGet packages, builds the app, and starts it.
5. Open the local address printed in the terminal (for example, `http://localhost:5295`).
6. Register a test account and sign in.

Keep the terminal window open while using the app. Press `Ctrl+C` in that window to stop the development server.

## Manual start (all platforms)

Open a terminal in the `StudyPlanner` folder and run:

```bash
dotnet --version
dotnet restore
dotnet build
dotnet run
```

The application applies the existing Entity Framework Core migrations automatically during startup and creates its SQLite database if it does not exist. You do not need to install the EF command-line tool just to run the application.

The project uses Entity Framework Core 8.0.32. If you need the EF command-line tool to inspect or create migrations, install/update the matching tool:

```bash
dotnet tool update --global dotnet-ef --version 8.0.32
```

If it is not installed yet, use:

```bash
dotnet tool install --global dotnet-ef --version 8.0.32
```

Then, from `StudyPlanner`, you can inspect or apply migrations with:

```bash
dotnet ef migrations list
dotnet ef database update
```

## Responsive design

The responsive stylesheet is `StudyPlanner/wwwroot/css/responsive.css` and is linked from `StudyPlanner/Components/App.razor`. Responsive page classes are used by the Dashboard, Courses, Assignments, and assignment-list components. The layout uses CSS grid and flexbox, responsive breakpoints, scrollable data-table containers, mobile navigation, touch-friendly controls, and keyboard-visible focus styles.

Suggested manual browser checks:

- 320 px and 375 px phone widths.
- 430 px large-phone width.
- 768 px and 1024 px tablet widths.
- 1280 px desktop width.
- Phone portrait and landscape orientation.
- Dashboard, Courses, Assignments, forms, filters, navigation and assignment-completion checkbox.
- Keyboard navigation and Lighthouse Accessibility audit.

Record actual outcomes and screenshots before reporting that a check passed.

## Project structure

```text
team-01-project/
├── StudyPlanner/
│   ├── Components/
│   │   ├── Account/
│   │   ├── Layout/
│   │   └── Pages/
│   ├── Data/
│   │   └── Migrations/
│   ├── Models/
│   ├── wwwroot/
│   │   ├── bootstrap/
│   │   ├── css/responsive.css
│   │   └── app.css
│   ├── Program.cs
│   └── StudyPlanner.csproj
├── docs/
│   └── how-to-use-study-planner.md
├── global.json
├── RUN-STUDYPLANNER.bat
└── RUN-STUDYPLANNER.ps1
```

## Database and local data

The SQLite database is created under `StudyPlanner/Data/app.db` when the application first starts. The database file is intentionally excluded from the source ZIP and Git so personal test accounts and local data are not distributed. Existing migrations are included in `StudyPlanner/Data/Migrations` and are applied automatically by `Program.cs`.

To reset your local development data, stop the app and back up or delete `StudyPlanner/Data/app.db`; the next application start recreates it from the migrations. Deleting this file also deletes local test accounts, courses and assignments.

## Git workflow

Create a feature branch before making changes. Build and test locally, commit only source changes, push the branch to your fork, and open a pull request to the team's agreed base branch. Ask a teammate to review the changes before merging.

## Live deployment

The original project README referenced `https://team-01-project.onrender.com`. Availability and deployment status should be verified with the team before relying on that URL for a demonstration.
