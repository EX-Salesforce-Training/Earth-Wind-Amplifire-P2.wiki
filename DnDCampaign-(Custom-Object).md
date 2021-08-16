## Custom Field List
- DnDCampaign Number - Auto Number, DnDCampaign-{0000}, start at 1
- Campaign Name - text (80)
- Campaign - Lookup Relationship, Campaign standard object
- Dungeon Master - Lookup Relationship, User standard object
- Region - Lookup Relationship, Region custom object
- Party - Lookup Relationship, Party custom object
- General Notes - Text Area (255)
- Summary - Text Area (255)
- Next Session - Date/Time
- Status - Picklist
- URL - URL (255)
- Address - Text (40)

### Purpose
The DnDCampaign custom object holds records that pertain to exactly one "Campaign" or story composed of one of more "sessions", A Campaign may have many sessions, with some taking years to complete and others taking only a single hours long session. 
Due to the confusing similarity to the standard object "Campaign" which is also used in the data structure this standard object uses the prefix DnD to distinguish it

### Record types
- Online
for when players meet or play on a website or service that facilitates games

- In-Person
for when players meet in person, must all be within the same region

### Page Layouts
- Online
associated with the Online record type
1. Identifier
2. Campaign
3. Dungeon Master
4. Region
5. Party
6. General Notes
7. Summary
8. Next Session
9. Status
10. URL

- In-Person
associated with the In-Person record type
1. Identifier
2. Campaign
3. Dungeon Master
4. Region
5. Party
6. General Notes
7. Summary
8. Next Session
9. Status
10. Address



### Structure
* DnDCampaign Number - Auto Number, DnDCampaign-{00000}, start at 1
  * Standard record incrementing number, unique to identify the currently at play game

* Campaign Name - text (80)
  * name of the campaign as the players refer to it, a semi-unique way for the players to feel at home

* Campaign - Lookup Relationship, Campaign standard object
  * Lookup relationship to the Standard Campaign Object, every new story module launched is turned into a campaign which have various prices and products associated with it

* Dungeon Master - Lookup Relationship, User standard object
  * The Dungeon Master is the one who runs the game, he or she controls every aspect of the setting and plot outside of the player-characters control including other non-player characters. When a Dungeon master is assigned to a game they have control over who can be added or removed from the game at any point in time. 

* Region - Lookup Relationship, Region custom object
  * The region is the part of the country where the game is played, usually a portion of or an entire state

* Party - Lookup Relationship, Party custom object
  * The part is the group of player-characters (PCs) that are actually in the game, a single party may have many PCs, furthermore a Party can play through multiple campaigns

* General Notes - Text Area (255)
  * Notes about the campaign that may be relevant, important points that may need to be either retained to easy reference

* Summary - Text Area (255)
  * A summary of the current situation or rundown of the previous session to refresh the DMs and Players memory

* Next Session - Date/Time
  * The next scheduled session, often subject to change it is important to display this prominently

* Status - Picklist
    1. New - recently created and awaiting final member assignments and the first session
    2. In Progress - for when games are being played, sessions are scheduled, and payments are being issued
    3. Idle - either payments haven't been issued or the next session hasn't been scheduled
    4. Canceled - payments went into default or all players quit
    5. Finished - the game was finished successfully and the party has moved on

* URL - URL (255)
  * for online record types only, the URL of the site where the players are meeting

* Address - Text (80)
  * for in-person record types only, the Address of the location where the players are meetings


### Related VisualForce Pages
There is no related visualforce page for this object
