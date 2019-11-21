# General ToDo
- [ ] Remove temporary hackiness - 'data1' references in \routes\reports.js and \views\reports\teamintel.pug (no longer need historical views)
- [x] When the pit scouting data is being changed, repopulate the inputs/drop-down menus with old data
   - [x] Change scouting.js get pit to get the event key and then the pit data_
   - [x] Send the pit data to the view
   - [x] Update view to pre-populate the fields with the pit data
- [x] Change link text(s) to [buttons] (or at least a link that looks like one e.g. add an underline or change the color) to demonstrate clickability
- [ ] Manual match schedule / scores - [[see details|Notes Manual match schedule scores]]
- [ ] Update pit scouting data in place (with prior values visible)
- [x] Upload photos of robots during pit scouting (look this up) > may need Express Generator or Formidable
   * [[ToDo Image uploads]]
   * [[https://www.w3schools.com]] ➞ uses Formidable
   * [[https://scotch.io/tutorials]] ➞ uses Express
- [ ] Improve data displays (D3.js?)
- [ ] Alliance selection process

# Data
- [ ] Change data retrieval to push rather than polling
- [ ] Make it easier to click button to update latest match data from TBA
- [ ] Generate pseudorankings for early on when there are no matches & no rankings from TBA (so team pick list works)
- [ ] User creation: Make it so that creating a support/exec user doesn’t destroy the server lol???
- [ ] Alliance selection process
   - [ ] Keep track of who is cap in each slot
   - [ ] Keep track of who is available
   - [ ] Keep track of who said no, can't be picked
- [ ] Analyses: In playoffs, relevance of AQ & FB to winning?
- [ ] In match scouting data, relevance of auto-scale to winning?
- [ ] Use OPR data to make match predictions?
- [ ] Ability to swap out/in pit scouts

# User interface
- [ ] Free-text options for pit scouting
   - [ ] Admin page to approve each free text input
- [ ] Add a “completed matches” page for list of all team stats from each match
- [ ] Allow multiple teams to login (jordan’s idea notes: https://i.imgur.com/d74gvhE.png notes: https://i.imgur.com/dFHXxJr.png )
- [ ] Create color palettes for each year
   - [ ] Add alliance color to match scouting page
   - [ ] Style Per-Team Stats page to be more legible (Sub-categories of auto, teleop, end)
- [ ] Update styling responsiveness so pages look OK on desktop as well as mobile
- [ ] Help info for pages
- [ ] Add team nicknames to other screens
   - [ ] Match scouting list
   - [ ] Match scouting page
   - [ ] Pit scouting page
   - [ ] Dashboard
- [ ] Align info readouts along vertical axis?
```javascript
    when "textblock"
    	div(class="w3-row")
    		div(class="w3-col w3-right-align w3-cell-middle" style="width:48%")
    			h4(class="gear-text-white") #{element.label}
    		div(class="w3-col" style="width:4%")
    			| &nbsp;
    		div(class="w3-col w3-left-align w3-cell-middle" style="width:48%")
    			h4(class="gear-text-white") <b>#{data[element.id]}</b>
```

# Admin interface
Admin options:
- [ ] See a scout’s upcoming assignments
- [ ] Be able to periodically rotate match scouting assignments (?)
- [ ] Audit match submissions - logs first, DB second, tabular view in UI eventually
- [ ] Help for scouters
- [ ] Adjust TBA match data ingestion to write numeric
- [ ] Enable TBA pushing data rather than manual on-demand pull

# Code cleanup/documentation (un-bold when cleaned up, un-italicize when fully documented)
- [ ] _reports/ (view folder)_
   - [x] audit.js
   - [x] adminindex.js
      * */admin/generatedata necessary still? - yes until we have volumes of scouting data
   - [ ] _**allianceselection.js**_
   - [x] checkauthentication.js
   - [ ] _**current.js**_
   - [x] dashboard.js
   - [ ] _**externaldata.js**_
   - [x] Index.js
   - [x] Login.js
   - [ ] _**manualinput.js**_
   - [ ] _**reports.js**_
   - [ ] _**scouting.js**_
   - [ ] _**scoutingpairs.js**_
   - [ ] _**teammembers.js**_
   - [ ] _**images.js**_
   - [ ] _**AvatarStorage.js**_
- [x] Change all getCurrent stuff to just use req.event.key and req.event.name

# Feedback
* “What did you change?” option for pit scouting
* TBA - Statuses data
* Past matches & upcoming matches for each team should be in the same place
* Colors of buttons are not clear
* (Idea) Let users view data from previous years; save color palettes and logo from old years for viewability

---

# Temporary notes
* db.scoutingdata.updateMany( {event_key: "2018mrcmp"}, { $rename: { "data": "data1" } } )

---

Example formatting
- [ ] Not yet done
- [x] Done
