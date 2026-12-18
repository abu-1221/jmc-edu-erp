# JMC EDU - college attendance and marks ERP

An attendance and marks ERP built for Jamal Mohamed College, Tiruchirappalli. Six roles, from student to super admin, each seeing only what it should.

Live sign-in: https://edutrack-two-mauve.vercel.app/

## Roles

Student, staff, department in-charge (own department only), director as the college admin, super admin, and a read-only parent view.

## What it handles

- Per-hour attendance against the college's day-order timetable, with present, absent, OD and leave states
- CIA and CA marks: staff enter a column and Save and Lock it; a locked column needs the director's approval to change
- Internal mark computation with configurable components
- Fees, receipts, announcements, library, syllabus uploads and a question bank
- Excel and PDF reports per class and per student
- Android APK that wraps the same web app, so one deploy updates both

## Screenshots

![Sign-in](jmc-edu-login.png)

## Not in this repo

Application code, college data and logins. The screenshot shows the public sign-in screen only; no student names, marks or fee amounts appear anywhere in this repository.
