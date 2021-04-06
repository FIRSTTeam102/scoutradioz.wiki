_This continues from [[part 2|Tutorial Hello World]] of the tutorial track_

## Part III - Create our DB and read stuff from it

### Step 1 – Install MongoDB

_Note: This should already have been done in [[part 0 and part1|Tutorial Setup]] of the tutorial track_

### Step 2 – Run mongod and mongo

Create C:/data/db (or D:/data/db, if your project folder is on a different drive)

Open a new command prompt or shell into that directory, and run `mongodb`

**C:/data/db**
```sh
mongod
```

You'll see the Mongo server start up. This is going to take a while if it's the first time, because it has to do some preallocating of space and a few other housekeeping tasks. Once it says "[initandlisten] waiting for connections on port 27017", you're good. There's nothing more to do here; the server is running. Now you need to **go back to your original command prompt** and type:

**C:\node\nodetest1\**
```sh
mongo
```

You'll see something like the following:

**Mongo Console**
```sh
MongoDB shell version v4.4.4
connecting to: mongodb://127.0.0.1:27017
MongoDB server version: 4.4.4
Server has startup warnings:
[a bunch of warnings that you can ignore for this tutorial]
>
```

Additionally, if you're paying attention to your mongod instance, you'll see it mention that a connection has been established. All right, you've got MongoDB up and running, and you've connected to it with the client. We'll use this client to manually work on our database, for a bit, but it's not necessary for running the website. Only the server daemon (mongod) is needed for that.

### Step 3 – Create a Database

The first thing we're going to do is create a database in which to store stuff. In your Mongo console, type the following:

**Mongo Console**
```sh
use nodetest1
```

Now we're using the database "nodetest1," which is great except nothing actually exists yet. To make the database exist, we have to add some data. We're going to start off by doing that right inside of the Mongo client.

### Step 4 – Add some Data

My favorite thing about MongoDB is that it uses JSON for its structure, which means it was instantly familiar for me. If you're not familiar with JSON, you'll need to do some reading, as I'm afraid that's outside the scope of this tutorial.

Let's add a record to our collection. For the purposes of this tutorial, we're just going to have a simple database of usernames and email addresses. Our data format will thus look like this:

**Mongo Console**
```js
{
    "_id" : 1234,
    "username" : "cwbuecheler",
    "email" : "cwbuecheler@nospam.com"
}
```

You can create your own `_id` assignment if you really want, but I find it's best to let Mongo just do its thing. It will provide a unique identifier for every single top-level collection entry. Let's add one and see how it works. In your Mongo client, type this:

**Mongo Console**
```sh
db.users.insert({ "username" : "testuser1", "email" : "testuser1@testdomain.com" })
```

Something important to note here: that `db` stands for our database, which as mentioned above we've defined as `nodetest1`. The `users` part is our collection. Note that there wasn't a step where we created the `users` collection. That's because the first time we add to it, it's going to be auto-created. Handy. OK, Hit enter. Assuming everything went right, you should see `WriteResult({ &quot;nInserted&quot; : 1 })`, which is Mongo's odd way of telling you everything went according to plan. That's not very exciting, though, so type this:

**Mongo Console**
```sh
db.users.find().pretty()
```

In case you're curious, the .pretty() method gives us linebreaks. It will return:

**Mongo Console**
```js
{
    "_id" : ObjectId("5202b481d2184d390cbf6eca"),
    "username" : "testuser1",
    "email" : "testuser1@testdomain.com"
}
```

Except, of course, your `ObjectId` will be different, since as mentioned, Mongo is automatically generating those. That's all there is to writing to MongoDB from the client app, and if you've ever worked with JSON services before, you are probably going "oh, wow, that's going to be easy to implement on the web." ... you're right!

A quick note on DB structure: obviously in the long run you're unlikely to be storing everything at the top level. There are a ton of resources on the internet for schema design in MongoDB. For example, Chris has a [[Five Minute React|https://closebrace.com/categories/five-minute-react]] series of tutorials which dives into it.

Now that we've got one record, let's add a a couple more. In your Mongo console, type the following:

