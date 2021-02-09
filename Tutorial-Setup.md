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

## Part I – 15 minutes of installing

If you're really starting from scratch, then getting everything up and running takes a little bit of time. None of it is difficult. Chris ran Windows 10 on his main machine, so it'll be slightly different for those on a Mac or Ubuntu or other *nix system, but it's principally the same thing in all cases.

### Step 1 – Install Node.js

This is really easy. Hit the Node.js website _(see above)_ and click the big green Install button for the LTS (long-term-stable) version. It'll detect your OS and give you the appropriate installer. Run the installer. That's it, you have installed Node.js and, equally important, NPM—Node Package Manager — which lets you add all kinds of great stuff to Node quickly and easily.

### Step 2 - Set up a project directory and install Express Generator

Find someplace on your device to store your projects. Chris used **C:\Node** in his original tutorial, but it can in any filesystem which you can write to (although, it's better if it's local and _not_ a remote filesystem).

* Open a command prompt
* cd to the directory in which you wish to keep your test apps (for the purposes of this tutorial, _C:\node_)

Once we have Node running, we need the rest of the stuff we're going to actually use to create a working website. To do that we're going to install Express, which is a framework that takes Node from a barebones application and turns it into something that behaves more like the web servers we're all used to working with (and actually quite a bit more than that). We need to start with Express-Generator, which is actually different than Express itself ... it's a scaffolding app that creates a skeleton for express-driven sites. In your command prompt, type the following:

`C:\node>npm install -g express-generator`