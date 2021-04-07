_This continues from [[Part 2|Tutorial #2: Hello World]] of the tutorial track._

## Part III – Create our DB and read stuff from it

### Step 1 - Install MongoDB

We're leaving our text editor for a bit and diving into the terminal. Make sure you've installed Mongo - see [Part 6 of Tutorial #1](https://github.com/FIRSTTeam102/ScoringApp-Serverless/wiki/Tutorial-#1:-Setup/_edit#step-6---install-mongodb).

### Step 2 - Run mongod and mongo

In the root of your C:/ drive (or whatever drive you have your tutorial directory), create a directory called "data" and a sub-directory called "db" with the following commands on Windows or Linux:

```
# Windows
mkdir C:\data
mkdir C:\data\db
# Linux
mkdir /data
mkdir /data/db
```

Now **open a new command prompt** because we're going to be running this database server while also running our Express server. But before you do that, VS Code has a trick up its sleeve. If you are using VS Code, hit Ctrl + ` on your keyboard (or click View -> Terminal). You can have as many command prompts as you want, all in the same window as your text editor! Click the + to add new instances, the trash can to close an instance, and the x to hide the terminal.

In the terminal, type the following command to launch MongoDB:

```sh
mongod
```

*If you get an error saying the system could not find the file specified, you may not have successfully added the MongoDB installation to your PATH. Make sure the filepath is correct, and restart VS Code or the terminal.*

*If it crashes with an error saying NonExistentPath, make sure C:\data\db (Windows) or /data/db (Linux) exists. If your project is on a different drive (e.g. D:\, make sure D:\data\db exists.)*