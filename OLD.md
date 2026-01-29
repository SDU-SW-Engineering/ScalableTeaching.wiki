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
