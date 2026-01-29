**DISCLAIMER!**
Everything in here is an archive from the old half completed wiki for Scalable Teaching. Most of this is written in 2022 and has not been opdated since. So, a lot of this is plain wrong and the rest is of questionable value, but it is kept here just in case.

# Task Repositories
Task repositories should be a separate project here on GitHub, but this wiki will make do for now. 

A task repository is essentially a central place each institution can save all its tasks. It provides a clear view of each task along with the following information:

- Name of the task
- Author(s)
- Description
- Tags
- Metadata, such as
  - Language: java, for example
  - Supported version: JDK 16
- Statistics about the task

This should make it easier for professors to get a good overview of what tasks they have available for their students and allow them to create new assignments linked to those tasks efficiently.

Furthermore, each task repository should be its separate service, running on its own endpoint (fx tasks.scalableteaching.dk)

## Revisioning

The task repository should also strive to make it easier to make revisions to a particular task, such that teaching assistants can make variations on tasks, for example, if they need to support a later JDK version or just want another flair. 

Revisioning should make it possible for the professor to see how a task has evolved through time and be able to pick an old version if deemed more fitting.

## Collaboration

Since each task repository is hosted and is isolated from the remaining part of the system, tasks can be easily shared between institutions. Partner universities should be able to add each other's task repositories to get a complete list of tasks comprised of each other's tasks.

Each institution hosts a tasks repository available to other institutions that hold an access token.

![connection](https://user-images.githubusercontent.com/4068103/166770855-da4caa27-3ba8-4a45-b46a-340f03cb49fb.png)

The picture above `SDU` allows the `Other University` to access their list of tasks and vice versa.

## Wireframes

From a workflow perspective, the workflow could be implemented as such:

Site admins add references to other task repositories:

![addsources](https://user-images.githubusercontent.com/4068103/166825482-8c4bb109-123d-4639-b1dd-254a5f592c8d.png)

The professor can then reference them when creating a new assignment, like so:

  1. Professor opens the "Create new assignment window," from here they can pick a task the students should solve:

  ![createtask](https://user-images.githubusercontent.com/4068103/166825571-f7175c29-a830-4024-93d8-94d2d5429dd6.png)

  2. List of tasks available from the different repositories. The professor can then look at tags to better understand what subjects the tasks are related to and who the supplying "institute" / university is.

  ![picktask](https://user-images.githubusercontent.com/4068103/166825612-4b7c4022-180f-47fb-8fac-7cfbfab32054.png)

 3. Task is picked, and the assignment can be created.

  ![picktask2](https://user-images.githubusercontent.com/4068103/166826031-c2a92dbf-4e81-4369-8af8-37612352f106.png)

# Grade overview

- **Role:** Professor
- **Use case:** Show a complete listing of students grades throughout a course and allows the professor to alter them.
- **Description:** Provides a quick overview of student grading (pass/fail). By clicking on a student the professor is prompoted with a view that shows revisision history of each grade given for each assignment along with the source of the grading. When manually altering a grade through this dialog, the system will no longer update the grade automatically.
  - Sources include:
    - Manually graded (in this case the grading will be referenced)
    - User (manual altered through the grade view)
    - Pipeline (the user has passed the subtasks)
- **Steps:** 
  1. Professor enters one of their courses
  2. Professor clicks the "Grading" tab
  3. A complete overview of each assignment and each student is shown.

# Monitor sub-task completion

- **Role:** Professor
- **Use case:** Aggregates student subtask completion to give a combined view on task completion
- **Description:** Allows the professor to inspect how many students completed each task along with showing the complete percenage (across participating students). Useful as it gives the professor a clear indication of where students may be lacking.
- **Steps:** 
  1. Professor opens analytics information about a specific task
  2. Selects the sub-task completion tab
  3. A listing of each task and their respective completion percentage is shown.

# Assignment tracks

- **Role:** Professor
- **Use case:** Allows the professor to watch when students are pushing code to their tasks.
- **Description:** This feature provides valuable feedback about when students are being active, by receving information from gitlab about pushes being done to tasks. Additinally it shows whether or not the push has been accepted (over deadline fx)
- **Steps:** 
  1. Professor creates an assignment
  2. Student starts the assignment
  3. As students push code to the task, push information is stored and presented under task analytics.

# Build monitoring

- **Role:** Professor
- **Use case:** Allows the professor to watch when builds are happening against the assignment
- **Description:** This feature provides valuable feedback about when students are being active, during an assignment. 
- **Steps:** 
  1. Professor creates an assignment
  2. Student starts the assignment
  3. As students push code to the task, the task runner logs information about each build.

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

# Create survey

- **Role:** Professor
- **Use case:** Create surveys for students as part of the assignment process
- **Description:** As a professor getting more insight in a students choice is often helpful. This feature allows the professor to create a form that the student needs to fill out as part of the hand-in.
Surveys are reusable and be utilized across many assignments.
- **Steps:** 
  1. Professor creates the survey (partially done)
     1. Enters form details
  2. Professor attaches the survey to an assignment
     1. Sets a given deadline for the survey
  3. Students are prompted to fill out the survey when the assignment is over*
     1. For automatically graded assignments this means that they have passed their tests
     2. For manually graded assignments the survey is available after the deadline.
  4. Once filled out the survey results are available to the professor under the survey page (partially done)

# Assignment sub-tasks

- **Role:** Professor
- **Use case:** Create optional and mandatory sub-tasks that is part of the task at hand.
- **Description:** In many cases, an assignment is comprised of many smaller tasks. This feature allows professors to create smaller tasks and then assign them a point value or simply just mark them as required. The professor can then set a threshold the student needs to pass in order to pass the assignment.
- **Steps:** 
  1. Professor creates the assignment
  2. Professor enters the sub-tasks meny and picks a grading scheme from below
     1. Manual (grading is done manually)
     2. Point-based (sub-tasks are assigned a number of points and a threshold needs to be reached for the student to pass)
     3. Required-tasks (only required tasks need to be completed to pass the assignment)
     4. Pipeline-success (a successful pipeline means that the assignment is completed)
     5. All tasks (all tasks must be completed)
     6. Number of tasks (x amount of tasks need to be completed in order to pass)

# Assignment tracks

- **Role:** Professor
- **Use case:** Gives students a choice regarding which assignments to pick, and locks them in one path. Useful for surveying. 
- **Description:** A track is akin to a folder only difference is when a student has started a task within a given track, they are no longer able to start other assignments from other tracks. Professors can use this functionality to survey students and provide extended flexibility.assignment.
- **Steps:** 
  1. Professor creates a base track
  2. Professor provides **x** amount of paths the student can choose from
  3. Assignments are created within a given track, as per usual.

# Grading results

- **Role:** Students
- **Use case:** Allows the student to gradually view their results
- **Description:** As a student, it's valuable to understand which part of an assignment you completed and which parts you were lacking. This feature allows the students to either:
  - Gradually view what sub-tasks they have completed when automatic grading is used
  - View results after a teaching assistant has graded the assignment
- **Steps:** 
  1. Student opens a given tasks
  2. Student pushes code to their task
  3. Student opens grading view on task page
  4. As tasks are completed the grading view is updated supplying information regarding which tasks are completed. 

