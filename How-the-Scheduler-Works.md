# How the Scheduler Works

1. **Conflict graph.** Two courses are connected when they share a student. Connected courses cannot be in the same slot or in neighbouring slots.
2. **Lower bounds.** Before searching, the program computes the fewest days that could work, from the busiest student and from the largest group of courses that all share students with each other. If the period is shorter, it reports "no solution" at once with the reason.
3. **Search.** The course with the fewest possible slots is placed first. When a course has no slot left, the search goes back and tries another placement.
4. **Restarts.** If the search takes too long, it starts again with a random order until the time limit of 3 seconds.
5. **Classrooms.** Each exam gets the smallest classroom that fits. A large course is split over several classrooms.
6. **Proposal.** If no schedule was found, the program looks for a larger number of days, and of slots per day, that works.

A separate class, `ScheduleValidator`, checks a finished schedule against all rules (**Schedule > Validate Schedule**).

## Sample data

All 20 courses share students with each other, so each exam needs its own slot with a free slot in between. A day of 4 slots has room for 2 of them, so 20 exams need at least 10 days.
