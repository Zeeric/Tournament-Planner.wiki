## In order to access the database via REST, the following calls can be used:

### For all tables
* GET : /{TABLENAME}/{ID} -> e.g. /user/1 (returns row with matching id)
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



## Advanced REST functionality + constraints:
(in production, these can only be called from a signed-in user)

### PUT
* add user to tournament (PUT : tournament/{tournament_id}/adduser/{user_id})

* add user to team (PUT : team/{team_id}/adduser/{user_id})
    * user has to join the tournament first
    * no maximum team size
    * everyone can add users

* add guest to team (PUT : team/{team_id}/addguest/{guest_name})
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

* generate bracket tree (POST : tournament/{tournament_id}/start)
    * initializes the bracket tree with size based on number of teams available

* pick a winner(POST : win/{bracket_id})
    * injects team_id of given bracket into parent bracket

* update score of bracket (bracket/{bracket_id}/score/{score})

### DELETE
* remove user from team(DELETE : team/{team_id}/remove/{user_id})

* remove user from tournament(DELETE : tournament/{tournament_id}/remove/{user_id})
    * user will be subsequently removed from any team of that tournament

* remove guest from team(DELETE : guest/{guest_id})

* delete tournament(DELETE : tournament/{tournament_id})
    * only the tournament creator can delete a tournament(TODO)

* delete team(DELETE : team/{team_id})