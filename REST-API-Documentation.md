## In order to access the database via REST, the following calls can be used:

### For all tables
* GET : /{TABLE}/{ID} -> e.g. /user/1 (returns row with matching id)
 * tables available: user, team, tournament, bracket, guest

### User specific
* GET : /user -> returns record from 'users' for currently signed in user
* GET : /user/tournaments -> returns array of tournaments the current user is participating in (ordered by date descending)

### Tournament specific
* GET : /tournament/{id}/users -> returns array of participants
* GET : /tournament/{id}/teams -> returns array of teams
* GET : /tournament/{id}/brackets -> returns array of brackets

### Team specific
* GET : /team/{id}/users -> returns array of users
* GET : /team/{id}/guests -> retuns array of guests

### Info
* CSRF protection is enabled for all calls, see: [Laravel CSRF Protection](https://laravel.com/docs/5.5/csrf)



## Advanced REST functionality + persistence layer constraints:
(in production, these can only be called from a signed-in user)

### PUT
* add user to tournament (PUT : tournament/{TOURNAMENT_ID}/adduser/{USER_ID})
    * only the tournament creator can add users (TODO)

* add user to team (PUT : team/{TEAM_ID}/adduser/{USER_ID})
    * user has joined the tournament first
    * maximum team size is not reached(TODO)
    * only team creator can add users(TODO)

* add guest to team (PUT : team/{TEAM_ID}/addguest/{GUEST_NAME})
    * maximum team size is not reached
    * every (signed in) team member can add guests
    

### POST
* create a tournament (POST : tournament/create) 
    * parameters: 
        * name
        * description 
        * public (0=false, 1=true)
        * size (important for tree generation, should be 2^n)
        * teamsize (allowed users per team)
    * returns JSON object of created tournament on success
    * creator will be added to tournament after creation(TODO)

* create a team (POST : team/create)
    * parameters: 
        * name
        * tournamentid (id of the tournament for this team)
    * returns JSON object of created team on success
    * user(creator) needs to be in tournament(TODO)
    * creator will be added to team after creation(TODO)


### DELETE
* remove user from tournament(TODO)
    * only the tournament creator can remove users

* remove user from team(TODO)
    * only the team creator can remove guests

* remove guest from team(TODO)
    * anyone can remove guests

* delete tournament(TODO)
    * only the tournament creator can delete a tournament
    * (all info will be lost!)

* delete team(TODO)
    * only the tournament creator/creator of the team can delete a team


* leave tournament
    * if creator leaves -> delete tournament

* leave team
    * if creator leaves -> delete team



### other

* generate bracket tree (POST : tournament/{TOURNAMENT_ID}/start)
    * initializes the bracket tree with size based on number of teams available