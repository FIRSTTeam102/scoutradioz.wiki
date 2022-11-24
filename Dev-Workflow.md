
# Visual Studio Code
1. Open **Visual Studio Code**
1. _If ScoringApp-Serverless is not already open:_ **File > Open Folder** or **Ctrl + K, Ctrl + O;** then open the folder containing this repository
1. **Ctrl + `** to open terminal
   1. Make sure either PowerShell or cmd is selected in the dropdown
   1. Enter `npm setup` to update dependencies (in the background, it runs `npm ci` in the project root and all 3 main Express functions)
   1. Enter `npm start` to run the developer script*.
1. To edit files, browse in the Explorer tab (**Ctrl + Shift + E**) and open by left-clicking once.

# Notepad++ and CMD windows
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

# If you need to update the database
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


---

# Notes