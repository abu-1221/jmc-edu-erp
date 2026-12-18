# Architecture

## Pieces

- **One web app, six role surfaces**: student, staff, department in-charge, director, super admin and a read-only parent view. Role and department checks run on the server for every request, so a student login cannot reach staff or admin data.
- **Attendance**: per-hour entries against the college's day-order timetable, stored per student, per subject and per date, with present, absent, OD and leave states. Percentages count only the hours where staff actually took attendance.
- **Marks**: staff enter a column and Save and Lock it. Once locked, a change needs a request that the director approves or denies, and the request stays on record.
- **Timetable**: day orders and periods set by the director, editable and kept until changed.
- **Reports**: Excel and PDF exports per class and per student.
- **Android**: an APK that wraps the same web app, so a web deploy updates the app without a new download.

## What is not here

Source code, database, credentials and college data. This repository is a case study: what the system does and how it is shaped.
