# Manual Grading of assignments

- **Role:** Professor
- **Use case:** Create an assignment for manual review
- **Description:** A professor can create an assignment that can be manually graded by teaching assistants (TA), using a set of guidelines for the TAs.
- **Steps:** 
  1. Professor prepares assignment in gitlab.
  2. Professor creates assignment on ScalableTeaching under a course.
     1. The assignment references the gitlab repository
     2. A start time and deadline is set
     3. Grading is set to **manual**
  3. Initially the assignment is hidden from students and only viewable until marked as visible
  4. Once visible students can see the assignment on the course page and if within the start and deadline they can start it
  5. After the deadline submissions are randomly divided between TA's
  6. TA's graded the assignents and students can view their results on the assignment page