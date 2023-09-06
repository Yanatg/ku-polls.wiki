## Goal
The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.
Another objective is to externalize data for security and portability.


## Features
1. The polls have an end-date, so the polls can not be voted after that date.
2. Administrators can edit polls' choices and modify ending dates.
3. The program have navigate bar.
4. Administrators can configure server's variables using an external file.


## Milestone
1. Ensuring polls date are closed after the specified date (Model Modification).
2. Modify the admin page to enable administrators to edit poll choices and modify ending dates.
3. Implement the configuration decoupling to allow administrators to configure server variables.


## Acceptance Criteria
1. Polls automatically close (voting is disabled) after the specified end date.
2. All links within the application lead to the correct pages.
3. All unit tests pass successfully.
4. User experience is significantly improved, offering smoother navigation and interactions compared to the previous version.
5. The user interface is aesthetically pleasing and visually enhanced.
6. The iteration2 branch functions flawlessly as a deployable application and is ready for merging into the master branch.


## Tasks
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/Yanatg/projects/1/views/2?filterQuery=iteration+1)