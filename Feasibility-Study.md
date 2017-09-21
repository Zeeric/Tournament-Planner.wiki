# Feasibility Study
## Languages and Libraries
### Framework: Laravel
* Our Tournament Planner application will be built on Laravel, an MVC framework for PHP. Requirements

### Framework: Bootstrap
* For HTML, CSS and JS
* Plugins build on JQuery

Framework: Vue.js
* For building UI

## Languages:
### Back end
* PHP
* SQL
### Front end
* HTML
* CSS
* JavaScript

## User Interface
![Mockup](http://abload.de/img/bildschirmfoto2017-09p6kvl.png)

## Division of Labor
### Front
Sophie
* Good at design and have some experience.
### Back
Eric
* Previous development experience with database structures and access.
Lukas
* Knowledge of web backend, good with advanced datastructures

## Sprint Plan
### Milestone 1
* Scaffold individual views as html with bootstrap classes.
* * Homepage
* * Authentication
* * * Login
* * * Register
* * Profile
* * Create
* * Bracket
* Finalize data schema
* * Create migrations each table/model
* * Create backend data models
* Implement RESTful API
* Build simple tournament case
* * Single elimination
* * Small, fixed size
### Milestone 2
* Expand tournament features
* * Modify size
* * Bracket layout (by-round placement)
* * Match stats
* * Teams in a round (not just 1v1 matches)
* Create user/team profiles
* * Features based upon ‘role’ in a given tournament
* Implement basic search feature for tournaments
* * Name
* * Type
* * Date
### Milestone 3
* Further improved tournament features
* * Types of tournaments
* * * Double Elimination
* * * Round Robin
* * Private vs public tournaments
* * * User invitations
* Mobile UI

## Work Policies
We will use a modified form of the gitflow branching model, comprised of `develop`, `master`, and `release` branches, along with various feature branches as warranted. The `master` branch will be reserved as the production branch, and will be used for automated deployments to the production server via webhooks. The `develop` branch will serve as starting point for feature branches, and feature branches will be merged back into `develop` once they are complete. Commits on the `release` branch will be used to mark the scheduled milestones, along with any other notable points of progress during the development cycle, and will be created by merging `develop` into `release`. Releases will be merged into master (and thus pushed to production) after a pull-request is approved.

In order to ensure consistency in development environments among each collaborator, the project utilizes Vagrant + Laravel Homestead.

## Preliminary DB Structure
![DB Structure](https://abload.de/img/bildschirmfoto2017-09o9ldn.png)