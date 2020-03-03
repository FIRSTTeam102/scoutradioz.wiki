## Routes
### Building a Route
Every route exports an instance of Express's Router class. For this example, let's build a basic route for user login, which will be called `user.js`.
```js
const router = require('express').Router();
module.exports = router;
```

### Tying Routes to URLs
Inside of `app.js`, we first load a route with `require`, and then tie it to its corresponding URL using `app.use`.
```js
//Load ./routes/user.js
const user = require('./routes/user');
//Tie the route to the URL https://scoutradioz.com/user
app.use('/user', user);
```

### Creating a method inside our route
For our router to respond to GET/POST requests, we use `router.get` and `router.post`, respectively. The first parameter is the URL, and the second parameter is a callback, which takes our **req** and **res** variables as parameters. See [[Function notes]] for info on **req** and **res**.

The URL parameter gets added on top of the "base" URL of our route, which we set inside `app.js`. If we want our login page to be at /user/login, we will make a GET handler for '/login':
```js
const router = require('express').Router();

router.get('/login', (req, res) => {
  
});

module.exports = router;
```
Note that `(req, res) => {}` is arrow notation for `function (req, res) {}`. Arrow notation helps keep our code from being too verbose.

### Rendering a page
Rendering a page is easy! See [[Code Views]] for notes on building views. Let's assume `./views/user/login.pug` has already been made, and has a form that submits a POST request to '/user/login'.

The method to render a view is `res.render.` The first parameter is the relative path to our view (in relation to the ROOT directory of `app.js`), and the second parameter is an object which contains variables that can be passed to our view. Our views all take a `title`, which sets the title of the page.