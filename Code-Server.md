# Server notes

* **req**: Request and request-related custom methods.
  * **body**: For POST requests, is an object w/ all input values that have been sent.
  * **query**: For GET requests, all query variables (e.g. ‘?a=true&b=foo’) contains a and b
  * db: Access mongo. req.db.get(“colName”).find( { } );
  * user: Returns user if logged in.
    * name: User’s name
    * subteam: Returns subteam of user; if support or mentor, they are admin.
  * **event**: custom object with current event
    * key: Event key in db
    * name: Name of current event 
  * client: node-rest-client object.
    * get: Submit a get request. req.client.get( url, args, callback )
  * tbaRequestArgs: Object that contains our API key for TheBlueAlliance. Stored in passwords collection.
* **res**: Response and response-related custom methods.
  * **render**: Renders a pug view. Use: res.render(‘./path/to/view’, { view: variables } );
  * **redirect**: Redirects user to another url. Use: res.redirect(‘/path/to/page’);
  * send: Sends plain text response.
  * sendStatus: Sends HTTP status code.
  * **locals**: Object that contains any variables that are accessible by the view engine. 
  * debug: Custom boolean, set equal to app.debug. If true, then all res.log calls will log to console.
  * **log**: Custom command that logs a message to the console if res.debug is true. Params:
    * message
    * (optional) Color, in quotes (“red” “cyan” “white” etc)
    * (optional) If true, then message will be logged no matter whether res.debug is true.
* **server information**
  * **forever-service**: https://github.com/zapty/forever-service 
  * **VirtualHost:**
    * Node.js server uses port 3000.
    * scouting.team102.org(:443) redirects to the server’s localhost:3000 via an Apache VirtualHost.
    * app.team102.org also redirects to scouting.team102.org.
  * **IMPORTANT:** SSL certificate must remain updated. Certificate must be renewed at least every 4 months.
    * While connected to SSH, use `sudo certbot`
    * Press enter and confirm with E to update certificates for all subdomains
    * Press 1 to not modify existing redirect settings
  * Server is run from the “www.remote” script under the scoringapp-2018 directory.
  * Command: `service scoringapp-2018 (restart/start/stop/status)`
