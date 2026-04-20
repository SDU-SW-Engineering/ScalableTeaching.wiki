# Instroduction
This page is intented mainly for teachers and teaching assistants (TA) guiding them through how to setup their courses and general tips and tricks for using the platform

# Course management
This section will cover the basics of creating a course, adding students and granting permissions to other teachers and TAs.

## Course creation
To create a course navigate to the courses overview and click the green "Create course" button or click [this link](https://scalableteaching.sdu.dk/courses/create)
Then you will be prompted to;
 - give the course a name (**please note:** this name can **not** easily be changed later)
 - choose if teachers should be given access to students repositories on GitLab. The recomended setting is to not grant this access since it can pollute teachers GitLab accounts with unwanted repositories. This setting can be changed later should it be necessary.

## Adding members (Teachers and TAs)
Adding members (both students, teachers, and TAs) is done through an enrollment link.
Members using the link will be added as students per default and then needs to be granted further permissions if needed.
This link can be obtained by navigating to `Courses view` then clicking on the course in question to get to the course overview page. Click the "Manage" button in the upper right-hand corner to get to the course management page. Once on the course management page the link will be in the upper right-hand corner.

**Please Note:** 
1. Students have to have been logged into the GitLab server atleast once before logging into Scalable Teaching for the first time
2. Students needs to be logged into Scalabe Teaching before the link will work.

## Granting permissions
Scalable Teaching has two roles, Teacher and Student. (A TA role is also planned see [issue #205](https://github.com/SDU-SW-Engineering/ScalableTeaching/issues/205))
All members added added using the enrollment link are students by default.
To grant the teacher role navigate to the course management page (for further instructions on this, read the previos section). Then click "Enrolled" uner "USER MANAGEMENT" in the left. 
Here you can see a list of all members enrolled into the course, find the member and select "Teacher" in the dropdown. The update will automatically be saved.

## Groups
**A group rework is planned in [Issue #253](https://github.com/SDU-SW-Engineering/ScalableTeaching/issues/253)**
Groups can be managed globally from the "Groups" tab on the Course management page.




# Tasks
This section will cover all featuers related to tasks.

Quick notes on terminology for this chapter:
 - Task: An actual object in Scalable Teaching, refferes to any work a student has to do.
 - Excercise: A type of Task that does not require handing in the completed work. This is behavior achived through module configuration of a task.
 - Assignment: A type of Task that needs to be handed in, often for grading and feedback. This is behavior achived through module configuration of a task.
 - Project: Whenever a student start a task they are assigned a project. Depending on the module configuration projects can contain information on a students progress through a task, a link to the students repository and/or the students grade

## Creating a task
Task creation is done by navigating to the "Tasks" tab on the course overview page.
Tasks can either be shown in groups in the main list or as special tasks in the sidebar on the right and they can easily be move around between groups and between the main list and sidebar.

When clicking the "Create task" button a popup for entering the task name will appear, this name can also be changed later.
**Please note:** all tasks in a course must be given unique names.
Once a name has been entered you will be taken to the "Basic Information" page for the Task. All information on this page must be set before the task can be published to students. This information can also be changed later.

Once the basic information is set modules need to be configured for tasks to have the appropriate behavior.
The modules and recomended configuration will be covered later.


## Project management
Whenever a student starts a task they are assigned a project. This is mainly relevant when the Template-modul is active since the project keeps track of a students assigned repository.
Projects can be reset by students under the "Settings" tab in the task view. Projects can also be reset by teachers by navigating to the "Students" tab in the sidebar in the task admin view.
Projects can only be reset if it is before the deadline and the student has not marked the task as completed (if the "Mark as Done" module is enabled).

## Modules
Task behavior is dictated by a seriese of modules. This chapter will cover all of the modules, what they do, if they depend on or conflict with any other modules and lastly any notes or good-to-knows when using the module.
### Mark As Done
**Purpose:** Allows students to manually track their progress through tasks
**Dependencies:** None
**Conflicts:** Subtasks, Subtask Grading and Feedback, Automatic Grading
**Notes:**
### Link Repository
**Purpose:** Allows a teacher to give students code contained in a GitLab repository
**Dependencies:** None
**Conflicts:** None
**Notes:** The exact behavior is sligthly changed if the Template-modul is enabled. When the Templade-modul is dissabled it assignes the students the "Reporter" role to the template repository. When the Templade-modul is enabled the template repository is forked for each student and they are assigned the "Developer" role.
### Template
**Purpose:** To give each student their own repository for a task and thereby the abillity to hand-in their work.
**Dependencies:** Link Repository
**Conflicts:** None
**Notes:** If many projects are likley to be created in a short amount of time the use of the Preload Repositories module is heavily recomended to minimize straine on the GitLab server.
### Subtasks
**Purpose:** To allow for the creation of subtasks guiding students students through a task.
**Dependencies:** Template
**Conflicts:** Mark as Done
**Notes:** This module requires either the "Automatic Grading" or "Subtask Grading and Feedback" module installed, to allow grading subtasks.
### Automatic Grading (Out of order)
**Purpose:** To allow Scalable teaching to automatically mark tasks as passed or failed depending on the certain criterea.
**Dependencies:** Build Tracking
**Conflicts:** Mark as Done
**Notes:**
### Build Tracking
**Purpose:**
**Dependencies:**
**Conflicts:**
**Notes:**
### Subtask Grading and Feedback
**Purpose:**
**Dependencies:**
**Conflicts:**
**Notes:**
### Automatic Download
**Purpose:**
**Dependencies:**
**Conflicts:**
**Notes:**
### Protected Files (Out of order)
**Purpose:**
**Dependencies:**
**Conflicts:**
**Notes:**
### Preload repositories
**Purpose:**
**Dependencies:**
**Conflicts:**
**Notes:**

## Recomended settings
### Excercises
### Graded tasks


***
