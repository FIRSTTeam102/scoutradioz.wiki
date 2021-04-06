_This continues from [[part 0 and part1|Tutorial Setup]] of the tutorial track_

## Part II – OK, Fine, let's do "Hello, World!"

Fire up Visual Studio Code. Point it at your nodetest1 directory and open **app.js**. This is kind of the heart of your, well, app. Not a big surprise there. Here's a breakdown of what you're going to see:

**C:\node\nodetest1\app.js**
```js
var createError = require('http-errors');
var express = require('express');
var path = require('path');
var cookieParser = require('cookie-parser');
var logger = require('morgan');

var indexRouter = require('./routes/index');
var usersRouter = require('./routes/users');
```

This creates a bunch of basic JavaScript variables and ties them to certain packages, dependencies, node functionality, and routes. Routes are kind of like controllers in this setup – they direct traffic and also contain some programming logic (you can establish a more traditional MVC architecture with Express if you like. That's outside of the scope of this article). Back when we set up this project, Express created all of this stuff for us. We're going to totally ignore the user route for now and just work in the top level route (controlled by c:\node\nodetest1\routes\index.js).

**C:\node\nodetest1\app.js**
```js
var app = express();
```

This one's important. It instantiates Express and assigns our app variable to it. The next section uses this variable to configure a bunch of Express stuff.

**C:\node\nodetest1\app.js**
```js
// view engine setup
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'jade');

app.use(logger('dev'));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
app.use(cookieParser());
app.use(express.static(path.join(__dirname, 'public')));

app.use('/', indexRouter);
app.use('/users', usersRouter);
```

This tells the app where to find its views, what engine to use to render those views (Jade), and calls a few methods to get things up and running. Note also that the final line of the second block is telling Express to serve static objects from the /public/ dir, but to make them actually seem like they're coming from the top level (it also does this with the views directory). For example, the images directory is `c:\node\nodetest1\public\images` ... but it is accessed at http://localhost:3000/images.

That final block, the last two lines, is important. It's telling Express that requests to `http://localhost:3000/` should use the index router (which is defined up near the top of the file), and requests to `http://localhost:3000/users` should use the users router file.

**C:\node\nodetest1\app.js**
```js
// catch 404 and forward to error handler
app.use(function(req, res, next) {
  next(createError(404));
});

// error handler
app.use(function(err, req, res, next) {
  // set locals, only providing error in development
  res.locals.message = err.message;
  res.locals.error = req.app.get('env') === 'development' ? err : {};

  // render the error page
  res.status(err.status || 500);
  res.render('error');
});
```



