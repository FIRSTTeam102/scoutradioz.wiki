_Credit goes to Christopher Buecheler for his April 2018 version of [[The Dead-Simple Step-By-Step Guide for Front-End Developers to Getting Up and Running With Node.JS, Express, and MongoDB|https://web.archive.org/web/20180917062700/https://closebrace.com/tutorials/2017-03-02/the-dead-simple-step-by-step-guide-for-front-end-developers-to-getting-up-and-running-with-nodejs-express-and-mongodb]] - the content below is his text and content tweaked in places for Scoutradioz specifics!_

# The (Updated) Dead-Simple Step-By-Step Guide for Front-End Developers to Getting Up and Running With Node.JS, Express, and MongoDB

Set up the full stack and have a webpage running in 30 minutes. Make it talk to your DB in another 30.

## Introduction

If you check out the original page above, Chris got us to having a web project up and running which uses Node.JS, the Express framework, the Pug HTML pre-processor (which used to be called Jade), and MongoDB for data - it can read to and write from the DB. From there, the sky's the limit.

We're going to show you how to get all of this stuff set up. We're lightly assuming that you're a front-end developer who knows HTML5/CSS3/JavaScript well enough that we don't have to explain those. If that's you, then this should be a solid primer.

Your app will look pretty, it will connect to a DB, it'll get some results, and it'll do stuff with those results. Then for kicks we'll also make it save data to the DB. Through it all, Chris will explain what the code does, and how to write it, instead of just giving you massive functions to stare at. We'll go from nothing even installed, to a DB-driven web app written in a language you fully understand, and the foundation necessary to build additional functionality into your app. And we'll do it in about 60 minutes of installation and coding time.

## Part 0 - Download all the things

Software to download & install (if you don't already have them):
* Visual Studio Code (IDE): https://code.visualstudio.com 
* Git: https://git-scm.com/downloads 
* MongoDB Community Server: https://www.mongodb.com/try/download/community 
* NodeJS: https://nodejs.org/en/ _(Download LTS version)_

### Part 0a: Make sure scripts can run on the system
Recently, on Windows 10 machines, the default security policy is such that scripts are not allowed to execute. If this is the case on your computer, you will need to change that policy. Not to worry, it is simple.

First, to check what your current security policy is, open PowerShell and enter the following command:
```powershell
Get-ExecutionPolicy -list
```
If it returns something like the following, where the only defined policy is Restricted, you will need to change the policy to allow remote signed scripts.
```sh
        Scope ExecutionPolicy
        ----- ---------------
MachinePolicy       Undefined
   UserPolicy       Undefined
      Process       Undefined
  CurrentUser       Undefined
 LocalMachine      Restricted
```
To do so, in PowerShell, enter the following, then press Y when prompted:
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```
You _may_ need to do this as administrator if it gives you an error. After it is successfully changed, scripts will be able to run on your system.

## Part I – 15 minutes of installing

If you're really starting from scratch, then getting everything up and running takes a little bit of time. None of it is difficult. Chris ran Windows 10 on his main machine, so it'll be slightly different for those on a Mac or Ubuntu or other *nix system, but it's principally the same thing in all cases.

### Step 1 – Install Node.js

This is really easy. Hit the Node.js website _(see above)_ and click the big green Install button for the LTS (long-term-stable) version. It'll detect your OS and give you the appropriate installer. Run the installer. That's it, you have installed Node.js and, equally important, NPM—Node Package Manager — which lets you add all kinds of great stuff to Node quickly and easily.

### Step 2 - Set up a project directory and install Express Generator

Find (or make) a folder someplace on your device in which to store your many Node projects. Chris used **C:\Node** in his original tutorial, but it can in any filesystem which you can write to (although, it's better if it's local and _not_ a remote filesystem).

* Open a command prompt
* Locate (or create) the directory in which you wish to keep your Node apps (for the purposes of this tutorial, _C:\node_)
* cd to that directory

Once we have Node running, we need the rest of the stuff we're going to actually use to create a working website. To do that we're going to install **Express**, which is a framework that takes Node from a barebones application and turns it into something that behaves more like the web servers we're all used to working with (and actually quite a bit more than that). We need to start with **Express-Generator**, which is actually different than Express itself ... it's a scaffolding app that creates a skeleton for express-driven sites.

In your command prompt (e.g., at `C:\node>`), type the following:

```sh
npm install -g express-generator
```

The generator should auto-install, and since it (like all packages installed with -g) lives in your master NPM installation directory, it should already be available in your system path.

While we're here, also install **nodemon**:

```sh
npm install -g nodemon
```

Now, let's use our generator to create the scaffolding for a website.

### Step 3 – Create an Express Project

We're going to use Express and Pug, but not the Stylus CSS preprocessor (which people often use in this stack). We're just going to use straight CSS for right now. We have to use Pug or another templating engine to gain access to our Node/Express-based data. Pug's not hard to learn if you already know HTML, just remember that you really have to pay attention to indentation or things will go badly wrong.

A quick note on indentation: everything is this tutorial has been normalized to 2-space indents. If you want to use four spaces, or actual tabs, that's just fine by me. But, again, YOUR INDENTATION MUST BE CONSISTENT or Pug will throw errors. Not just "all tabs" or "all spaces" but you must be very, very careful to make sure that everything is indented the exact right amount. For example, in Pug, the following:

```pug
body
  h1
  ul
    li
```

... is VERY different from:

```pug
body
  h1
    ul
      li
```

(that second piece of code would nest the UL inside of the H1 ... which you obviously don't want).

Anyway, still in `c:\node` or wherever you're storing your node apps, type this _(change nodetest1 to a different project name if you want)_:

```sh
express nodetest1
```
**Note:** If you get an error saying that running scripts is disabled on your system, check part 0a above.

Hit enter and watch it go. You'll see something like this:

```sh
C:\node>express nodetest1
   create : nodetest1\
   create : nodetest1\public\
   create : nodetest1\public\javascripts\
   create : nodetest1\public\images\
   create : nodetest1\public\stylesheets\
   create : nodetest1\public\stylesheets\style.css
   create : nodetest1\routes\
   create : nodetest1\routes\index.js
   create : nodetest1\routes\users.js
   create : nodetest1\views\
   create : nodetest1\views\error.jade
   create : nodetest1\views\index.jade
   create : nodetest1\views\layout.jade
   create : nodetest1\app.js
   create : nodetest1\package.json
   create : nodetest1\bin\
   create : nodetest1\bin\www

   change directory:
     > cd nodetest1

   install dependencies:
     > npm install

   run the app:
     > SET DEBUG=nodetest1:* & npm start
```

### Step 4 – Edit Dependencies

OK, now we have some basic structure in there, but we're not quite done. You'll note that the express-generator routine created a file called **package.json** in your `nodetest1` _(or whatever you named it)_ directory. Open this up in a text editor and it'll look like this:

```json
{
  "name": "nodetest1",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "start": "node ./bin/www"
  },
  "dependencies": {
    "cookie-parser": "~1.4.3",
    "debug": "~2.6.9",
    "express": "~4.16.0",
    "http-errors": "~1.6.2",
    "jade": "~1.11.0",
    "morgan": "~1.9.0"
  }
}
```
This is a basic JSON file describing our app and its dependencies. We need to add a few things to it. Specifically, calls for MongoDB and Monk. Let's make our dependencies object look like this:

This is a basic JSON file describing our app and its dependencies. We need to add several things to it to match the Scoutradioz workflow. Some will be used now, and some will be introduced later.
```json
"dependencies": {
    "@firstteam102/http-errors": "^1.0.2",
    "@firstteam102/monk-fork": "^0.0.2",
    "@firstteam102/scoutradioz-utilities": "^1.0.49",
    "bcryptjs": "^2.4.3",
    "body-parser": "^1.19.0",
    "colors": "^1.4.0",
    "dotenv": "^8.2.0",
    "express": "^4.17.1",
    "express-async-handler": "^1.1.4",
    "express-session": "^1.17.1",
    "express-useragent": "^1.0.15",
    "log4js": "^6.3.0",
    "mongodb": "^3.6.6",
    "passport": "^0.4.1",
    "passport-local": "^1.0.0",
    "pug": "^3.0.2",
    "serve-favicon": "^2.5.0"
}
```
For the curious, here is a short explanation of each dependency.
- @firstteam102/http-errors: This is a small module that allows for specific HTTP errors to be thrown from within routes.
- @firstteam102/monk-fork: This is a fork of the Monk database API which utilizes a more up-to-date version of MongoDB.
- @firstteam102/scoutradioz-utilities: This is our own database utilities package which provides a cleaner and easier way of creating database requests (with additional logging and caching).
- bcryptjs: This is used for hashing passwords.
- body-parser: This package makes it easy to get the contents of HTTP requests.
- colors: Allows colorful logging (not necessary, but a nice-to-have feature)
- dotenv: Allows for configuration files
- express: This is the framework that our entire app uses!
- express-async-handler: Utility that lets us catch errors inside async functions. You'll learn what that means later.
- express-useragent: Helps us see the useragent of who connects to our website.
- express-session, passport, and passport-local: We use the three of these for user sign-in and sessions.
- log4js: A debug logger utility. We use log4js instead of Morgan.
- pug: This is our view engine, which renders HTML.
- serve-favicon: This package improves performance when the user requests a favicon.
