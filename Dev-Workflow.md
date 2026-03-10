## Setting up with the Devcontainer (recommended workflow)

To use the new Docker workflow, make sure to have [Visual Studio Code](https://code.visualstudio.com) and [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed. [MongoDB Compass](https://www.mongodb.com/try/download/compass) is additionally recommended but not required; if not Compass, install some other method to access the local Mongo database.

Make sure the _Dev Containers_ extension is installed in VS Code.

> Special note: If you only have 8GB of RAM (as opposed to 16 or more), it's recommended that you specifically instruct WSL (Windows Subsystem for Linux) to use fixed amounts of memory - see the ** note at the bottom of this page.

Next:

1. Create an empty folder in your home folder, `~/.aws`. This is for your AWS credentials and it will be mounted from the host machine to the devcontainer. You can populate the important files (`credentials` and `config`) later.
1. If you are using Linux:
    1.  Add the following environment variable: `export USERPROFILE=$HOME`. We had to use the Windows environment variable "USERPROFILE" to make the mount work on both systems.
1. Start VS Code; hit F1 to open the Command Palette and run 'Dev Containers: Clone Repository in Named Container Volume'; enter the repo url (go to https://github.com/FIRSTTeam102/scoutradioz and in the green Code button, copy the HTTPS URL)
1. Use the default container storage location, 'vsc-remote-containers'. When it asks for the folder name, name it **scoutradioz**
1. It may take _loooong_ a while for the container to set up!
1. Once it's ready, open a new terminal window (Ctrl + \`) and then run `yarn dev`. It may take a while to get started, but the website should launch and be accessible at http://localhost:3000.

### Initial log-in

As part of the docker setup process, a trimmed-down snapshot of the Scoutradioz database will be imported into a new volume on your local machine.
This snapshot has data originally recorded from The Gearheads, but with all personal information removed and randomized usernames.
The default org password is `password`. All users except for *00 Dev Account* are set to the **Scouter** permission level.

1. Once the app is running, open http://localhost:3000/ and log in
   - If you see the "2024 Week 0" homepage, click the 'Login' button _(or)_ use ≡ menu in the upper left to 'Change Organization' and then follow the next bullet
   - If you're on the "Welcome to Scoutradioz" org selection page, make sue the middle option is selected, 'Logging in to Scout', then select the 'Login' button
1. Log in to *00 Dev Account* and choose a password, and then that account will have **Global Admin** permission levels.

### 2025-01-13: Temporary additional steps

We'll be updating the database image but in the short term, you can do a few additional steps.

1. If you go to http://localhost:3000/frc102/reports/allteammetrics and you see the table - but there are no colors - you'll want to "recalculate derived metrics"
   - Go to http://localhost:3000/frc102/manage
   - Click 'Recalculate derived metrics' (under "Event data") - this will show a plain white screen with text like "SUCCESS - done in 230 ms ..."
   - Now if you go to http://localhost:3000/frc102/manage the red-green heat map should be showing  👍

### Setting up connecting to The Blue Alliance (TBA)

The one major feature missing in the database snapshot is an API key for The Blue Alliance, so you will not be able to fetch data from TBA until you do the following:

1. Create a TBA account: https://www.thebluealliance.com/account
1. After signing in, navigate to *Read API Keys*. Create a new key and then copy the key (should look something like `Eejoa6qcahNOAhgMyMtkbU5cNt4bvPmt2r5XAl2a8f0XNdmNbYsLnosZnlOQijST`)
1. Add the TBA Auth key to the database by doing the following:
    1. While the database is running, connect to mongodb://localhost:27017 using Compass _(or whatever Mongo DB utility you installed)_ and navigate to the `app` database.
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

### Accessing your devcontainer from another device on the same network (e.g., a phone)

From https://stackoverflow.com/questions/67983378/specify-listening-address-0-0-0-0-for-forwarded-port-in-vscode-remote-containers

In VSCode settings, set the **Local Port Host** setting to "All Interfaces"
> Remote: Local Port Host

* If it's set to "localhost", devContainers forwarded ports will only listen to 127.0.0.1.
* When set to "allInterfaces", it will listen to 0.0.0.0.

## Resuming dev container development
1. Open Docker Desktop
1. Open **Visual Studio Code**
1. _If 'scoutradioz in scoutradioz [Dev Container]' does not automatically open:_ **File > Open Folder** or **Ctrl + K, Ctrl + O;** then open the folder containing this repository
1. **Ctrl + `** to open terminal
   <!-- JL note: Don't know why I put the "make sure powershell or cmd is selected" thing, especially in the devcontainer notes -->
   <!-- 1. Make sure either PowerShell or cmd is selected in the dropdown -->
   1. **If this is the first time setting up,** enter `yarn setup` (in the background, it runs `yarn install` in the project root and all 3 main Express functions)
   1. **If this is NOT the first time setting up**, Enter `yarn update` to update the internal packages linked within this repository (`scoutradioz-utilities`, etc.) 
   1. Enter `yarn dev` to run the developer script*.
1. To edit files, browse in the Explorer tab (**Ctrl + Shift + E**) and open by left-clicking once.

## For developers with access to the production database:
### If you need to update your local database from prod

1. Make sure `mongod` is running
1. In Compass, connect to `mongodb://127.0.0.1:27017/`
1. In Compass, drop the `app` database
1. Open PowerShell or bash in some temporary folder that is NOT connected to an automatic cloud backup service
1. Enter `mongodump --uri "{Full connection string to prod database}" --db prod`
1. Enter `mongorestore ./dump/prod --db app`
1. Close cmd or PowerShell

### If you need to update QA or Test from Prod

1. Open PowerShell or bash in some temporary folder that is NOT connected to an automatic cloud backup service
1. Delete `./dump/prod` and `./dump/qa` / `./dump/test` if they exist
1. Back up QA or Test:
	- `mongodump --uri "{Full connection string to qa or test database}"`
1. Download prod:
	- `mongodump --uri "{Full connection string to prod database}"`
1. Connect to the remote database cluster in Compass
1. Drop the QA or Test database
1. Back in PowerShell or bash, enter `mongorestore --uri "{Full connection string to QA or Test database}" --db {qa or test} ./dump/prod` to upload the contents of `./dump/prod` (the prod database download) to the QA or Test database

### To be able to publish to AWS from the devcontainer:

Docker does not by default mount your AWS credentials from a host machine to the remote containers volume, and the syntax to do so is different depending on the host OS. The simplest solution is to manually add your AWS credentials to the volume.

1. In the AWS console, go to IAM and create an access key, and save the access key ID and secret access key.
1. In a new terminal in your devcontainer, run `mkdir -p ~/.aws`, then `code ~/.aws/credentials`. This should open a new file in your current vs code instance.
1. Enter your credentials file with the following syntax:
    ```
    [default]
    aws_access_key_id=<key id>
    aws_secret_access_key=<secret key>
    ```
1. Save and now AWS CLI should work properly.

## * Notes on VS Code installation

When installing VS Code for the first time, might as well install all the options (checkboxes). Next: when you click on the 'source control' icon, click 'Download Git for Windows', download, and install.

When installing Git for Windows, use the defaults **except**:
* Choose 'Checkout as-is, commit Unix-style endings'
* Choose 'Use Windows default console window'

Also in VS Code - in the Extensions, install "Dev Containers"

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