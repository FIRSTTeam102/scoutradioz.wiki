# Function notes
### This is for _custom_ properties of `req` and `res`, and other notes for the primary function workflow. 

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
* **Lambda information**
