## Introduction
The goal of our team is to develop a Tournament-Planner Web-App that features responsive design, allowing (single-elimination) tournaments to be set up with ease.
This report depicts the progress after the first sprint and outlines encountered problems as well as our plans for sprint 2.

## Intended Progress
### Front-/Back end communication
Currently, the application has been using Laravel's blade templating engine for pushing data from the database to the frontend. We had planned on moving to a frontend based Single Page Application (SPA) approach using Vue.js, but within the time-frame, were only able to implement basic frontend routing between a handful of Vue components. We did not get into implementing an API on the backend by which we would be able to base SPA, as there were complications while implementing the models and schema.

### Database
To achieve a solid foundation for the persistence layer of our application we planned to set up migrations in combination with the schema builder of Laravel(our PHP Framework). This would guarantee a functional database on start-up and allow future modifications of the database to be feasible by adding migrations. 
Furthermore we planned to set up active record classes (in this case eloquentORM models) for all tables to be able to work with Laravel's efficient query builder in the future.

### UI Design
First we mockup the structure of the web page, which is very important to see what functions we need in the front and back-end. After mocking up the structure, we start programming the html-pages we need in the beginning for testing the back-end and communication of front and back-end. 
The model now is more a sketch and needs to put in more UI and UX designs.

## Progress Reflection
### Database
Before starting to set up the actual database, we decided to scratch the initial preliminary database schema and develop a new one that fits our more specific requirements. Implementing all tables and relations via migrations required more research, but could be done with no issues. While creating models for our tables we encountered a problem regarding composite primary keys, but could solve it by making changes to the affected tables.

## Problems encountered
### Missing support for composite primary keys
eloquentORM, the active record implementation of Laravel, does not support composite primary keys, which required us to rethink some aspects of the database schema and change it via migrations. 

### Laravel Homestead set up
Setting up Laravel Homestead as the development environment for our project turned out to be fairly complex to manage on a per project basis and sparked some problems, especially at the beginning of the sprint.

### Learning Vue.js
Considerable time was spent becoming familiar with the Vue.js documentation. Although some members of the group have had some exposure to Vue.js in the past, our plans to create a SPA required additional time investments that proved to be more than was originally anticipated.

### Team member left
During the final week of the sprint Eric left us without any contribution in the form of solving assigned issues.  

## Projected Progress
For the next sprint, we plan to have the frontend UI/UX largely finalized, with further refinements to the tournament tree component planned for the following sprint. The components which are essential to the functioning of the application, namely the forms for creation/editing of tournaments, users, and teams, will be functional. We will begin development of the more involved components of the UI/UX, namely the graphical representation of tournaments. Additionally, we will begin implementing the tournament scheduling algorithm on the backend.

## Status of burn down chart
//TODO

## Conclusion
During the first sprint we came to the conclusion, that we need to be more clear when assigning tasks and hold team meetings more frequently when problems arise. We will have to scale back the project as a whole for it to be manageable with a team of three.