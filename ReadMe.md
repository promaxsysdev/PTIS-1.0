PTIS - Public Transport Information System
PTIS is a public transport information system for KMT Kolhapur. It includes passenger and admin modules, route search, stop details, fare lookup, bus timing, feedback, reports, and management screens.

Project status
Workbook/screens defined.

Database created.

HTML prototype completed.

Android implementation in progress.

Tech stack
Android Studio

Java

XML layouts

REST API backend

Relational database

Git / GitHub

Repository structure

text
ptis/
├── android/
├── backend/
├── prototype/
├── docs/
├── scripts/
├── README.md
├── .gitignore
└── LICENSE
Android folder structure

text
android/
├── app/
│   ├── src/main/java/com/example/ptis/
│   ├── src/main/res/layout/
│   ├── src/main/res/drawable/
│   └── AndroidManifest.xml
├── build.gradle
├── settings.gradle
└── local.properties
Git branch workflow
main - stable production branch.

develop - integration branch.

feature/<module-name> - one branch for one module or screen.

bugfix/<issue-name> - bug fixes.

release/<version> - release preparation.

hotfix/<issue-name> - urgent production fix.

Module roadmap
Passenger modules
Splash screen.

Login screen.

Passenger home.

Route search.

Route details.

Fare lookup.

Bus timing.

Feedback.

Passenger profile.

Tourist info.

Admin modules
Admin login.

Admin dashboard.

Manage routes.

Manage stops.

Manage fares.

Manage schedules.

Reports.

Local setup
Prerequisites
Android Studio installed.

JDK configured.

Git installed.

Backend API running.

Database available.

Run locally
Clone the repository.

Open the android/ folder in Android Studio.

Sync Gradle.

Configure local API and database URLs.

Run on emulator or physical device.

Development rules
Use one feature branch per module.

Keep main stable.

Match screen names and validation rules with the workbook.

Reuse UI componen
