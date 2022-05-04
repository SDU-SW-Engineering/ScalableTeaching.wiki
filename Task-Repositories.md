Task repositories should be a separate project here on GitHub. The task repository should serve as a web service that allows institutions to share tasks. 

Each institution hosts a tasks repository available to other institutions that hold an access token.

![connection](https://user-images.githubusercontent.com/4068103/166770855-da4caa27-3ba8-4a45-b46a-340f03cb49fb.png)

The picture above `SDU` allows the `Other University` to access their list of tasks and vice versa.

## Wireframes

From a workflow perspective, the workflow could implement as such:

Site admins add references to other task repositories:

![addsources](https://user-images.githubusercontent.com/4068103/166825482-8c4bb109-123d-4639-b1dd-254a5f592c8d.png)

The teacher can then reference them when creating a new assignment, like so:

  1. Teacher opens the "Create new assignment window," from here they can pick a task the students should solve:

  ![createtask](https://user-images.githubusercontent.com/4068103/166825571-f7175c29-a830-4024-93d8-94d2d5429dd6.png)

  2. List of tasks available from the different repositories. The teacher can then look at tags to better understand what subjects the tasks are related to and who the supplying "institute" / university is.

  ![picktask](https://user-images.githubusercontent.com/4068103/166825612-4b7c4022-180f-47fb-8fac-7cfbfab32054.png)

 3. Task is picked, and the assignment can be created.

  ![picktask2](https://user-images.githubusercontent.com/4068103/166826031-c2a92dbf-4e81-4369-8af8-37612352f106.png)


