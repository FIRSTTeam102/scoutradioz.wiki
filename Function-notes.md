### Custom properties of Express objects
[https://expressjs.com/en/4x/api.html](https://expressjs.com/en/4x/api.html)
* **req**: Request and request-related custom methods.
  * **user**: Logged-in user.
    * Data structure of user can be found in [[Data structures]]
  * **event**: custom object with current event
    * key: Event key in db
    * name: Name of current event 
  * **authenticate**: Custom method to check if a user is authenticated to access a page.
    * parameter accessLevel (int): Access level of page. (See .env for the values of accessLevel)
  * **shortagent**: Object containing ip, device, os, and browser of the request useragent.
  * **requestTime**: System time of the start of the current request. Used for logging/performance tracking.
* **res**: Response and response-related custom methods.
  * **redirect**: Built-in function to redirect user. To send user an alert card, use custom query:
    * **alert**: Message to alert user. Usage: `res.redirect('/path/to/redirect?alert=Hello world.');` Note: Spaces and special characters are automatically URL encoded.
    * **type**: Type of notification card to display. (See [[Front-end classes]] for more info.) Usage: `res.redirect('/path/to/redirect?alert=Uh oh, error!&type=error')`
### Middleware
Custom middleware functions are located inside `helpers/usefunctions.js`. This is to reduce clutter inside `app.js`.
### Database
Database utilities are located inside `utilities.js`. The module wraps database calls into async functions, without needing to manually define collections inside every route.
Each method inside `utilities.js` is documented with jsdoc.
* Sample usage: `const teams = await utilities.find('teams', {}, {$sort: {team_number: 1}});`
