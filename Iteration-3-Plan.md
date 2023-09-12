## Goal
The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.
Another objective is to externalize data for security and portability.


## Features
1. User accounts and ability for users to login and logout.
2. A visitor must login in order to submit a vote or change his vote(s).
3. An authenticated user is allowed only 1 vote per poll, but he can change his vote anytime while voting is allowed for a poll.
4. A user can change his vote on a poll during the voting period, and his new vote replaces his old vote.
5. If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected. For example, a radio button is pre-selected for his previous vote.
6. Add a link for “Login” or “Logout” to web pages. It is good UI design if these links appear in the same place on all pages (e.g. a common header or sidebar).
7. Anyone can view the list of polls and poll results (same as before)


## Milestone
Certainly! Here's a rephrased version of your application development tasks:

1.** Authentication Implementation and Database Migration:**
   Develop a web application using Django where users can log in with valid credentials. This involves setting up the authentication system and migrating the necessary database changes.

2. **Authentication Mixin for Voting:**
   Implement an authentication mixin to ensure that only authenticated users can access and use the voting functionality within the application.

3. **Admin Page Enhancement for User Management:**
   Enhance the admin page to allow administrators to create, edit, and delete user credentials. This involves modifying the Django admin interface to provide user management capabilities.

4. **User Interface and User Experience Enhancement:**
   Improve the overall user interface (UI) and user experience (UX) of the application to make it more user-friendly and visually appealing.


## Acceptance Criteria
1. Only authenticated user can login and can vote only one choice for each question.(The choice is changeable)
2. The application pass all the tests.


## Tasks
All tasks were recorded on the [Project Board for Iteration 3](https://github.com/users/Yanatg/projects/1/views/3)