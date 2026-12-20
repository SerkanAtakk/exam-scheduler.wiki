# Exam Scheduler

Exam Scheduler is a desktop application for Windows and macOS. It is made for a Student Affairs office and reads the classrooms and the course attendance lists from files and builds the exam schedule of an exam period.

![Schedule by day](https://github.com/SerkanAtakk/exam-scheduler/raw/main/docs/screenshots/4_schedule_by_day.png)

## What it does

- Imports classrooms, courses, students and attendance lists from CSV files, and imports them again after a change.
- Lets the user add, edit and remove the imported data.
- Builds a schedule for a chosen number of days and slots per day.
- Shows the schedule by day, by course, by classroom and by student, and exports it as CSV.
- Says when no schedule exists, explains why, and proposes more days or more slots.

## Rules that are never broken

1. A student has no two exams in the same slot.
2. A student has no exams in two consecutive slots of a day.
3. A student has at most two exams a day.
4. A classroom hosts one exam per slot and never exceeds its capacity.

## Pages

- [[Installation]]
- [[User Guide]]
- [[How the Scheduler Works]]
- [[Development]]

SE 302 term project, Section 1, Team 8.
