## Users
  * **_id**: (ObjectID) Inherent Mongo object property
  * **org_key**: Key for the organization that this user is tied to.
  * **name**: Display name of user.
  * **role_key**: Key for the user's role (for permissions). Must exist in roles collection.
  * **password**: Either hashed password of the user's choice, or "default." If it's set to "default", then login will be compared to the hashed password matching the user's org_key in the orgs collection.
  * **org_info**: (Object) Info about the user that's tied to their organization.
    * ** subteam_key**: Key for the user's subteam. Must exist in orgs collection, under config/members/subteams
    * ** class_key**: Key for the user's class (grade, mentor, etc). Must exist in orgs collection, under config/members/classes
    * ** years**: Number of years the user has been in the organization / FIRST team.
    * ** seniority**: Number that's been dynamically created for use in scoutingpairs. (Mike, feel free to add more detail if you'd like
  * **event_info**: (Object) Info about the user that's tied to the current event.
    * ** present**: (true/false) Whether this person is present at the current event.
    * ** assigned**: (true/false) Whether this person is assigned to a team at the current event.
  * **visible (true/false) Whether the user shows up on lists (e.g. member management, login)

## Roles
  * **_id**: (ObjectID) Inherent Mongo object property
  * **role_key**: Unique key for this permission role. Each user has a role_key.
  * **label**: User-friendly label for this role, which displays on webpages.
  * **access_level**: (integer) Webpage access level of this permission role. Higher is "better." If a webpage's required access level is higher than a user's role's access level, then the page will not load. If the page's required access level is equal to or lower, then the page will load.

## Orgs
  * **_id**: (ObjectID) Inherent Mongo object property
  * **org_key**: Unique key for this organization. Each user is tied to an org through the org_key.
  * **nickname**: User-friendly label/nickname for this organization, which displays on webpages.
  * **team_number**: Number of associated FIRST team.
  * **team_key**: Unique key of associated FIRST team.
  * **default_password**: Hashed password that everyone must enter to log in to the organization, whether they have a password or not.
  * **config**: (Object) Configuration settings for the organization. This will probably be very populated at some point.
    * **subteams**: (Array) The list of subteams in this organization. Every element is:
      * **(Object)
        * **subteam_key**: Unique key for this subteam. Users have it under org_info/subteam_key.
        * **label**: User-friendly label for the subteam that displays on webpages.
    * **classes**: (Array) The list of classes in this organization (e.g. freshman, senior, mentor, parent) Every element is:
      * **(Object)
        * **class_key**: Unique key for this class. Users have it under org_info/class_key.
        * **label**: User-friendly label for the class that displays on webpages.