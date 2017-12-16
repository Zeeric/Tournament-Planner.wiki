# Abstract
Everyone has attended a tournament once. Some of you may be organized one and determined that there is lots of work to do. You have to find a location, a caterer and the biggest work to reach all people who want to take part in this tournament. 
If you have reached them, you have to organize how and when do the teams line up and what happens when the first round is finished. 

This web application is a tournament planner, helps you managing the teams and registrations. You can create as many tournaments as you like and manage them from wherever you are. There are just a few clicks and not almost that much work, as you do it by yourself.

# Introduction
(The following is a description of how the final product was supposed to serve and function. Due to unforeseen complications in our team, results are limited to functioning parts.)  
Tournament planner is for everyone who wants to host a Tournament and automatically have all matches set up with one click. You only have to fill out the date, time, team size, number of teams and specify the users who can edit the tournament.  
While the tournament is running, all the scores can be filled into the table of matches and the next round of matches is automatically set up.  
A responsive UI allows for an optimal viewing pleasure on both desktop computer and mobile devices. Keeping track of a running tournament is possible by updating relevant parts of the site in real time utilizing a custom-designed REST API.  


# Tournament Planer
The functioning parts of our web application are divided in front- and back-end.  

## Front-End:
The working front-end is HTML with CSS. Because of problems in the Team, there is only a hard-coded web page.  
The grid system is based on the Bootstrap grid system. Divided into 12 columns where you can lay on the div Objects. So you easily classify your tables and form inputs.  
All the rows are within these 12 columns so the structure looks like this:  

`<div class=”row”>`  
	`<div class=”col-*-3>`  
		...  
	`</div>`  
	`<div class=”col-*-5>`  
	        ...  
	`<div class=”col-*-2>`  
		...  
	`</div>`  
`<div class=”col-*-2>`  
		...  
	`</div>`  
`</div>`  


For the UI we wanted a fresh modern design but also very simple. Today the web pages are very often in a flat design with fade effects. So we used the simple black and white and combined it with a color that you could recognize easily. It’s aquamarine because these three colors implement a clear functionality and with not using normal blue, it fits the actual modern web pages.  

![Navigationbar](https://abload.de/img/navbarkhjaw.png)
![Navigationbar hover](https://abload.de/img/navbar_hovero6p53.png)

The simple web page includes that the user could easily use this page without much explaining. Having implement hover effects, does the user tell where a button or an input object is. With the navigator, it is easy to get wherever the user wants and have an overview. Maintaining the clearness, there are only a few interlaced pages.  

![Form Input](https://abload.de/img/forminput3cry6.png) ![Form input hover](https://abload.de/img/forminput_hoverhxr2o.png)

Link: https://youtu.be/vUO0hg88fM0
This video shows how the web application could have looked like.  

## Back-End:
The Back-End of our application is completely written in PHP using the Laravel framework, which features database management (MySQL), an active-record implementation (EloquentORM), the possibility to set up routes for a REST API and more.  

### Database
![Databaseschema](https://abload.de/img/databaseschemex7sgy.png)
The database schema had to undergo various changes until it reached its final form and met our requirements. Since we wanted to make it possible for users to join tournaments first (without having to join teams), the two tables “local teams” and “tournaments” are separated, but there are checks in place that verify that a user has joined the tournament before joining a team. It is possible to add guests to a team whose names will be stored in a separate table.  
Brackets will be automatically generated on request and contain a “node_id” value, which resembles their position in the bracket tree via implicit numbering.  
We set up the DB tables using Laravel’s database migration feature, which presents us some kind of version control for tables, columns, and constraints, making changes to existing tables easier to roll back.  
When setting up the active record classes (eloquent models), we discovered that composite primary keys are not supported and had to alter the tables to have one artificial primary key per table.  

### Bracket-Tree generation:
Every generated bracket tree for single elimination tournaments can be described as a perfect binary tree with every inner node having two children and every leaf node having the same distance to the root node.  
The numbering of the brackets starts at 0 (root node, a placeholder for the winner of the tournament) with the result that the parent node id can be derived from a given node id i via (i-1)/2.  
Since the given number of teams at the start of a tournament is not always equal to the number of leaf nodes in a perfect binary tree, a logarithmic change of base can be used to determine how many nodes are required to generate the next bigger tree:  

`i = number of teams available`  
`n= number of nodes required for the next bigger, perfect binary tree`  
`n = 2 * pow(2, ceil(log(x) / log(2))) -1`  

The resulting leaf nodes have their 'team_id' set to that of a random, available team and remaining leaf nodes will be left empty.  

### REST-API:
To access the persistence layer and back-end logic from the front end, a custom REST API with the following goals in mind was implemented:  
* retrieve any relevant table row and related rows as JSON Objects
    * e.g. retrieve all tournaments a specific user is participating in
* create/delete tournament
* create/delete teams
* assign/remove users to tournaments/teams
* add guests to teams
* generate bracket tree depending on a number of available teams in the tournament
* update scores of brackets
* let teams progress through tournament tree  

The full list of available REST calls can be found in the “REST API Documentation” wiki page.  
As of now, no checks regarding who called the API are made. This would require a working authentication middleware and proper CSRF-token checks.  

# Software​ ​ Engineering​ ​ Code​ ​ of​ ​ Ethics​ ​ and​ ​ Professional​ ​ Practice​  
**1.01. _Accept full responsibility for their own work._**  
Through individual journals for each team member, GitHub’s commit history and limited usage of the ZenHub extension, full responsibility of completed tasks could be acknowledged.  

**2.01. _Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education._**  
When setting up the development environment with Laravel Homestead, important information about possible errors had to be exchanged. Tasks were designed to fit the individual areas of competence and could be solved combining existing knowledge and further research.  

**2.06. _Identify, document, collect evidence and report to the client or the employer promptly if, in their opinion, a project is likely to fail, to prove too expensive, to violate intellectual property law, or otherwise to be problematic_**  
Our good ambitions, in the beginning, overshadowed the increasing unreliability of some team members, leading to failure of the project.  

**3.05. _Ensure an appropriate method is used for any project on which they work or propose to work._**  
The scrum approach suggested frequent meetings, which were difficult to manage because of the difference in time zones. Keeping our journals up to date gave us an overview of time invested by individual team members.  

**4.03. _Maintain professional objectivity with respect to any software or related documents they are asked to evaluate._**  
Personal preference was not important when determining which technologies and software to use. Professional objectivity was kept even when unexpected problems and difficulties arose.  

**7.05. _Give a fair hearing to the opinions, concerns, or complaints of a colleague._**  
Concerns and opinions regarding technical details, in the beginning, could always be discussed in team meetings or answered with delay, but complaints about the reliability of team members were not taken seriously enough. 

**8.02. _Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time._**  
Given the fast-paced sprints and the amount of time spend on resolving merging issues, we were required to train and optimize the given abilities.  

**8.03. _Improve their ability to produce accurate, informative, and well-written documentation._**  
Especially when developing the custom REST API and designing the database schema, the ability to document/visualize the formation in the process was trained and improved.  

# Teamwork Reflection
At the start of the project, we hold extensive skype meetings to discuss and settle on relevant technologies for our application. This took us some time since experience and expectations varied among team members. After coming to terms, we started working separately up until a point where we had to come back together to discuss the progress, problems encountered and potential questions. Time difference made it difficult to keep up regular meetings but did not get in the way too much.  
In the middle of the project, Eric left us with no further information on what he had done so far, leaving us with more work to split up between the remaining members of the team.  
At this point, we started to have difficulties determining and assigning tasks, especially due to having many tasks depending on each other and being fewer people in the team.  
It was essential to have everyone doing their job and to show reliability, but Joseph seemed less invested in the project, making it hard to communicate and discuss progress and problems in our team. Having good faith, we put trust in him with smaller, but important tasks, which he assured us he could do. In the last week, our project was strongly depending on his cooperation, but his unreliability lets to the failure of the project.  

# Conclusions
In the end, it is a project where we could learn a lot from it. It’s hard work to manage a team which is across two continents and has no coordinator who has the overview of every step you make. You have to handle different types of people in a short time, which you don’t know before, and to be well tempered is sometimes not the best way to reach the goal.  
If everybody would have stayed at the project and do their tasks reliable, it would have been easy to reach the goal and have a good working and looking web application.
We really feel sorry for not having a running system and failed so much. 