## Routes
### Building a Route
Every route exports an instance of Express's Router class. For this example, let's build a basic route called `user.js`.
```js
const router = require('express').Router();
module.exports = router;
```

### Tying Routes to URLs
Inside of app.js, we first load a route with `require`, and then tie it to its corresponding URL using `app.use`.
```js
//Load ./routes/user.js
const user = require('./routes/user');
//Tie the route to the URL https://scoutradioz.com/user
app.use('/user', user);
```

### Creating a method inside our route
For our router to respond to GET/POST requests, we use `router.get` and `router.post`, respectively. The first parameter is the URL, and the second parameter is a callback, which takes our **req** and **res** variables as parameters. See [[Function notes]] for info on **req** and **res**.

The URL parameter gets added on top of the "base" URL of our route, which is set inside
```js
const router = require('express').Router();
module.exports = router;
```