the component structure is as follows: 
* Root
  * MuiThemeProvider
    * Provider
      * App
        * BrowserRouter
          * Pages
            * Header
            * Switch
              * Routes

the following routes will render depending on the current url path
* /
  * Home page
* /login
  * A login/signup page
* /routes/:id
  * A profile of a specific route
* /areas/:id
  * A profile of a specific area
* /areas/:id/new
  * A form to create a new Route in the current area
