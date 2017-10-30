## In order to access the database via REST, the following calls can be used:

### For all tables
* GET : /{table}/{id} -> e.g. /user/1 (returns row with matching id)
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


to be continued...
