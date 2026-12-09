# Study Planner Test Plan and Results

Tested on the local build (commit 98ced51) and the live site: https://team-01-project.onrender.com

Testers: Heewoong Kim (functional testing), Cynthia Moyo (accessibility and responsive testing), Deborah Okolocha (privacy, dashboard and deployment checks)

| ID | Area | Test | Expected result | Result | Tester |
|----|------|------|-----------------|--------|--------|
| T1 | Accounts | Register a new account | Account is created and the user can log in | Pass | Heewoong |
| T2 | Accounts | Log in and log out | Login works and logout returns to the home page | Pass | Heewoong |
| T3 | Courses | Submit a course with an invalid name | A validation message is shown and nothing is saved | Pass | Heewoong |
| T4 | Courses | Add a course | The course appears in the list | Pass | Heewoong |
| T5 | Assignments | Add an assignment to a course | It appears with its due date and priority | Pass | Heewoong |
| T6 | Assignments | Edit an assignment | Changes are saved | Pass | Heewoong |
| T7 | Assignments | Delete an assignment | A confirmation step appears, then it is removed | Pass | Heewoong |
| T8 | Assignments | Mark an assignment complete | Status changes to Complete | Pass | Heewoong |
| T9 | Assignments | Use a past due date | Status shows Overdue | Pass | Heewoong |
| T10 | Assignments | Filter by status and priority | Only matching assignments are shown | Pass | Heewoong |
| T11 | Assignments | Sort the list | The list reorders as chosen | Pass | Heewoong |
| T12 | Privacy | Log in with a second account | It sees none of the first student's courses or assignments | Pass | Deborah |
| T13 | Dashboard | Open the dashboard | Counts, Overdue and Due this week lists are correct | Pass | Deborah |
| T14 | Accessibility | Lighthouse accessibility, local and live | Score 100 on mobile and 96 on desktop, 0 failed audits | Pass | Cynthia |
| T15 | Responsive | Dashboard, Courses and Assignments at 375 x 812 and 1366 x 768 | No overlap or layout problems | Pass | Cynthia |
| T16 | Deployment | Open the live site, register and log in | The site loads and works | Pass | Deborah |

## Issues found and fixed

1. Dates followed each computer's regional settings, so they looked different for each user. Fixed: dates now use one fixed format.
2. The "Not complete" label wrapped onto two lines on narrow screens. Fixed: status chips stay on one line.

## Known limits

- The free hosting plan sleeps after about 15 minutes without visitors, so the first page load can take a minute.
- The demo database resets when the live site restarts or redeploys, so users register again.
