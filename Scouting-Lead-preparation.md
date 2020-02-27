# Before event day
## Preparation
Scoutradioz synchronizes with [The Blue Alliance](https://www.thebluealliance.com/) to pull down all events and teams into the SR database. When TBA receives the match schedule for a given event, it pushes an update out which is received and consumed by Scoutradioz. When the TBA data has been received, the initial match schedule will appear for that event.
> You can see a running log of the push events at the [FRC Ticker](http://tba-notification-firehose.appspot.com/)

1. Log in and go to [Team Management](https://scoutradioz.com/manage)
1. Type in the ‘event key’ for the upcoming event and click “Set current eventId” (you can get event keys from [The Blue Alliance]()
   1. The ‘Current Event’ label should switch to the new ID
1. Go into [Scouting Pairs](https://scoutradioz.com/manage/scoutingpairs)
1. **Delete all pairs**; go back to [Team Management](https://scoutradioz.com/manage)

## Team member updates
1. Go into [Manage Members](https://scoutradioz.com/manage/members)
1. **Make any user changes** (if any needed) - add new, change names, change subteams
   1. _Change users one at a time_ - click **Update** for each row one change at a time

# Event day morning
## After final attendance is taken at the event site the first morning
1. Go into [Set who is present](https://scoutradioz.com/manage/members/present)
1. **Adjust checkmarks** and click **Update** {at bottom}; go back to [Team Management](https://scoutradioz.com/manage)
1. Go into “Scouting Pairs”
   1. Only non-leads & non-drive should be showing!
   1. If a _Team Lead_ is not at the event, and a Second needs to be elevated to Lead:
      1. Go back to [Manage Members](https://scoutradioz.com/manage/members)
      1. Change the subteam of the Second to ‘lead’
      1. Go back to [Scouting Pairs](https://scoutradioz.com/manage/scoutingpairs) - they should no longer appear in the lists
1. **Form the desired scouting subteams** - can be 1, 2, or 3 people
1. Click **Allocate teams to PIT SCOUTING**
   1. _**THIS ACTION DELETES EXISTING PIT SCOUTING DATA FOR THIS EVENT IF ANY EXISTS**_
   1. Re-type in your password to confirm; go back to [Team Management](https://scoutradioz.com/manage)
   1. **Click on the [Pit Scouting](https://scoutradioz.com/dashboard/pits) option in the top nav bar to see Pit Scouting assignments**

## Wait for the match schedule to be released and uploaded
> You can see a running log of the push events at the [FRC Ticker](http://tba-notification-firehose.appspot.com/)
1. Go into [Scouting Pairs](https://scoutradioz.com/manage/scoutingpairs)
1. Click **Allocate teams@matches to MATCH SCORING**
   1. _**THIS ACTION DELETES EXISTING MATCH SCOUTING DATA FOR THIS EVENT IF ANY EXISTS**_
   1. Re-type in your password to confirm; go back to [Team Management](https://scoutradioz.com/manage)
   1. **Click on the [Match Scouting](https://scoutradioz.com/dashboard/matches) option in the top nav bar to see upcoming Match Scouting assignments**
      1. The above creates a "scout-focused" schedule, where scouts 'follow' teams.

## Create a "every 5 matches..." schedule
With this option, you can also include support folks, parents, etc. in the process

1. Click **Clear all MATCH SCORING assignments**
1. Re-type in your password to confirm
1. Add in any support/etc. individuals you want included in the match rotation by checking additional names
   1. If you have 6 total scouts assigned + checked folks, then everyone will always be scouting
   1. If you have 9 total, then folks will be on for 10 matches, off for 5, on for 10, etc.
   1. If you have 12 total, then everyone will be on for 5, off for 5, etc.
      1. If you have more than 12, then folks will occasionally have longer breaks
   1. If you have (say) 18 total, then folks will be on for 5, off for 10, etc.
1. This will create a schedule up to the next break.

Once the last match before the break has been finished and updated in the DB, you will click this again to get a new schedule up to the _following_ break, etc.


