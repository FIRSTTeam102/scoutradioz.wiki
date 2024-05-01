# Shiny new devcontainer

_Calling this "new" may be a bit of a trap because it may be months before this is updated. But with that aside..._

To use the new Docker workflow, make sure to have [Visual Studio Code](https://code.visualstudio.com) and [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed. ([MongoDB Compass](https://www.mongodb.com/try/download/compass) is additionally recommended but not required.)

> Special note: If you only have 8GB of RAM (as opposed to 16 or more), it's recommended that you specifically instruct WSL (Windows Subsystem for Linux) to use fixed amounts of memory - see the ** note at the bottom of this page.

Next:

1. Start VS Code and run Dev Containers: Clone Repository in Named Container Volume... from the Command Palette (F1).  [name it **Scoutradioz**]
1. And then enter the repo url
1. It'll take a while for the container to set up. Once it's ready, open a new terminal window (Ctrl + \`) and then run `yarn dev`. It may take a while to get started, but the website should launch and be accessible at http://localhost:3000.

As part of the docker setup process, a trimmed-down snapshot of the Scoutradioz database will be imported into a new volume on your local machine.
This snapshot has data originally recorded from The Gearheads, but with all personal information removed and randomized usernames.
The default org password is `password`. All users except for *00 Dev Account* are set to the **Scouter** permission level. Log in to *00 Dev Account* and choose a password, and then that account will have **Global Admin** permission levels.

The one major feature missing in the database snapshot is an API key for The Blue Alliance, so you will not be able to fetch data from TBA until you do the following:

1. Create a TBA account: https://www.thebluealliance.com/account
1. After signing in, navigate to *Read API Keys*. Create a new key and then copy the key (should look something like `Eejoa6qcahNOAhgMyMtkbU5cNt4bvPmt2r5XAl2a8f0XNdmNbYsLnosZnlOQijST`)
1. Add the TBA Auth key to the database by doing the following:
    1. While the database is running, connect to mongodb://localhost:27017 and navigate to the `app` database.
    1. Click on the + button to create a collection. Name it `passwords`.
    ![image](https://github.com/FIRSTTeam102/scoutradioz/assets/11487870/ede0efff-f115-489c-9b5b-c087506ba5ab)

    1. Next, click Add Data -> Insert document.
    1. Delete the existing `{ _id }` junk and paste this in, but inserting the TBA key you copied earlier:
    ```
    {
        "name": "tba-api-headers",
        "headers": {
            "accept": "application/json",
            "X-TBA-Auth-Key": "(PASTE IN YOUR KEY HERE)"
        }
    }
    ```
    1. And lastly, press Insert. (MongoDB will still automatically create a new `_id` field for that entry anyways.)

Check *\*Info on the developer script* at the bottom for more info on what happens behind the scenes with `yarn dev`.

# Here be dragons... POSSIBLY OUTDATED INFO
The document below was last updated in November of 2022, it may contain some outdated information.

## Visual Studio Code
1. Open **Visual Studio Code**
1. _If ScoringApp-Serverless is not already open:_ **File > Open Folder** or **Ctrl + K, Ctrl + O;** then open the folder containing this repository
1. **Ctrl + `** to open terminal
   1. Make sure either PowerShell or cmd is selected in the dropdown
   1. Enter `npm setup` to update dependencies (in the background, it runs `npm ci` in the project root and all 3 main Express functions)
   1. Enter `npm start` to run the developer script*.
1. To edit files, browse in the Explorer tab (**Ctrl + Shift + E**) and open by left-clicking once.

## Notepad++ and CMD windows
1. Open **SourceTree**
   1. Click **fetch** to check for any commits made via other computers
   1. Click **pull** if there are any commits to get. _If there are no commits and nothing to push, skip steps c and d_
   1. _If you have to merge:_ Under (**File Info**?) Click the text box to commit the merge between your code and the new code; and click **merge** to merge.
   1. Click **push** to push your changes / merge to git.
1. Open **cmd** or **PowerShell**
1. To run Node.JS server and MongoDB
   1. Open C:\users\Team102\workspace\ScoringApp-Serverless (Should be pinned to Quick Access)
   1. **Shift + Right click** and **Open PowerShell window here**
   1. Enter `npm setup` to update dependencies (in the background, it runs `npm ci` in the project root and all 3 main Express functions)
   1. Enter `npm start` to run the developer script*.
1. To edit files, open whatever you need in Notepad++.

## If you need to update the database
1. Stop `mongod` if it's running (If you are running the developer script, stop it by pressing Ctrl + C twice)
1. Delete the contents of C:\data\db (or wherever your user-set `MONGODB_PATH` environment variable points to).
1. Open downloads folder; **Shift + Right click** and **Open PowerShell window here**
1. Enter either:
    - `mongodump --host {path to Atlas DB} --username {obfuscate} --password {obfuscate} --authenticationDatabase admin --db local`
    - `mongodump --uri "{Full connection string}"`
1. Enter `mongorestore --host localhost`
1. Close cmd or PowerShell
1. Restart `mongod` or the developer script
  

## * Info on the developer script:
1. It will run all necessary scripts and commands inside child threads: 
    - MongoDB
    - Compilation of static TS->JS files, in watch mode
    - Compilation of static LESS->CSS files, in watch mode
    - The two main Express functions (Primary and Upload)
1. If you get an MongoDB error: Check C:\data\db. If it does not exist, create it.
    - If you wish to change where your database is located, set an environment variable `MONGODB_PATH` to specify where the database should be opened.
1. To restart Primary and Upload, simply type `rs` into the console and press enter.

## ** If you only have 8GB of RAM:
1. Open File Explorer and navigate to `C:\Users\{yourWindowsUsername}`
1. Create a file called **.wslconfig** _(NB, it must start with a period '.' character!)_
1. In this file put the following contents:
```
[wsl2]
memory=5GB
processors=4
swap=6GB
```
_(tune as needed)_

---

# Notes