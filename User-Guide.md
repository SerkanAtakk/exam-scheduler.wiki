# User Guide

The full manual is inside the program: **Help > User Manual** or F1.

## 1. Import the data

Choose **File > Import Folder** and select the folder with the data files. The program recognises each file by its content. **File > Load Sample Data** loads the example data.

Two files are required: classrooms with capacities, and attendance lists. The course list and the student list are optional.

Lines that cannot be read are skipped and listed with their line numbers. Read the warnings after each import.

![Data tab](https://github.com/SerkanAtakk/exam-scheduler/raw/main/docs/screenshots/1_data.png)

## 2. Choose the exam period

Enter the number of days and the number of slots per day on the **Settings** tab. The start date, the exam times and the optimisation goal are set here too.

![Settings tab](https://github.com/SerkanAtakk/exam-scheduler/raw/main/docs/screenshots/2_settings.png)

## 3. Generate the schedule

Press **Generate Schedule** (F5). Wait until the search ends before you import files or press F5 again.

If the exams do not fit, the program explains why and proposes a larger period. The sample data does not fit into 5 days of 4 slots; it needs 10 days.

![No solution](https://github.com/SerkanAtakk/exam-scheduler/raw/main/docs/screenshots/3_no_solution.png)

## 4. View and export

Use the tabs **By Day**, **By Course**, **By Classroom** and **By Student**. **File > Export Schedule** saves all four views as CSV files.

![Schedule of a student](https://github.com/SerkanAtakk/exam-scheduler/raw/main/docs/screenshots/6_schedule_by_student.png)

## Keyboard shortcuts

| Key | Action |
|---|---|
| F1 | User manual |
| F5 | Generate the schedule |
| F6 | Validate the schedule |
| Ctrl+O | Import a folder |
| Ctrl+Shift+O | Import files |
| Ctrl+S | Save the data files |
| Ctrl+E | Export the schedule |
