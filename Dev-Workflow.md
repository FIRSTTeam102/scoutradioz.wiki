Includes references to shortcuts on _GEARHEADS-8_

# Notepad++ and CMD windows
1. Open **SourceTree**
   1. Click **fetch** to check for any commits made via other computers
   1. Click **pull** if there are any commits to get. _If there are no commits and nothing to push, skip steps c and d_
   1. _If you have to merge:_ Under (**File Info**?) Click the text box to commit the merge between your code and the new code; and click **merge** to merge.
   1. Click **push** to push your changes / merge to git.
1. Open **cmd** or **PowerShell** (MongoDB)
   1. Enter `mongod` and keep the database running
   1. If you get an error: Check C:\data\db. If it does not exist, create it.
1. To run Node.JS server
   1. Open C:\users\Team102\workspace\ScoringApp-2018 (Should be pinned to Quick Access)
   1. **Shift + Right click** and **Open PowerShell window here**
   1. Enter  npm install if there are any new packages to install
   1. Enter nodemon start
1. To edit files, open whatever you need in Notepad++.

# Visual Studio Code
1. Open **Visual Studio Code**
1. _If ScoringApp-2018 is not already open:_ **File > Open Folder** or **Ctrl + K, Ctrl + O;** then open C:\users\Team102\workspace\ScoringApp-2018
1. **Ctrl + `** to open terminal
   1. Make sure either PowerShell or cmd is selected in the dropdown
   1. Enter `mongod` to run the database
   1. If you get an error: Check C:\data\db. If it does not exist, create it.
1. Add a new terminal (**Ctrl + Shift + `** or the **+** next to dropdown)
   1. Enter `npm install` if there are any new packages to install
   1. Enter `nodemon start`
1. To edit files, browse in the Explorer tab (**Ctrl + Shift + E**) and open by left-clicking once.

# If you need to update the database
1. Stop `mongod` if it's running
1. Delete the contents of C:\data\db.
1. Open downloads folder; **Shift + Right click** and **Open PowerShell window here**
1. Enter `mongodump --host team102.org:27017 --username {obfuscate} --password {obfuscate} --authenticationDatabase admin --db local`
1. Enter `mongorestore --host localhost`
1. Close cmd or PowerShell
1. Restart `mongod`

---

# Notes
- Inside the root of the server's directory lies a `.dbUser` file. It contains, in JSON format, a `username` and `password` for the app to access the database. For security purposes, it is not uploaded to github.
