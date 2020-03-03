### Routes
Every route exports an instance of Express's Router class.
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