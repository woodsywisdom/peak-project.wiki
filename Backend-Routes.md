# API Endpoints

## users
* _GET api/users/_
  * Returns all users
* _POST api/users/
  * Sign-up for a new account

## session
* _GET api/session/_
  * Checks that the current session matches the current user
* _PUT api/session_
  * Log in to your account
* _DELETE api/session_
  * Log out of your account

## csrf
* _GET api/csrf/token_
  * verifies that your current token is valid

## routes
* _GET api/routes/id_
  * Returns details of a specific route with associated Area and author User
* _POST api/routes/_
  * Creates a new route
* _PUT api/routes/id_
  * Edits a route's details
* _DELETE api/routes/id_
  * Removes a route that was created by the current user
* _GET api/routes/twenty-classics_
  * Returns a set list of the best climbs in the country

## areas
* _GET api/areas/id_
  * Returns the profile of a specific area with all routes

## states
* _GET api/states/all_
  * Returns an array of all States with associated areas

