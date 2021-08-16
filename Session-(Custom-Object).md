### Custom Field List
- Session Name - text
- DnDCampaign - Master-Detail relationship
- Number - number (3,1)
- Scheduled - Date/Time
- Status - Picklist
- Summary - Text Area (255)

### Purpose
A record of current, past, or planned sessions. Sessions are the actual planned get together where the game is played. A campaign may consist of a single session or several hundred, sessions may be stopped before planned, or may be canceled

### Record Types
No additional record types are needed

### Page Layouts
The Default page layout is sufficient

### Structure
* Session Name - text
  * sessions can be named simply "Campaign-Name #1" or have "Episodic names" depending on the preference of the DM and players

* DnDCampaign - Master-Detail relationship
  * A session CANNOT exist without a DnDCampaign approved by the company

* Number - number (3,1)
  * the number of the session in regards to the DnDCampaign, if a session must be interrupted the following session can be a decimal

* Scheduled - Date/Time
  * the notoriously difficult to keep scheduled date/time, can be changed if needed

* Status - Picklist
  1. Planning
    * the default planning is when the DM is creating their notes and getting ready for the game itself
  2. Pending
    * after planning is finished and a date is set
  3. In-Progress
    * from the beginning of the session until the last dice is put away
  4. Ended
    * once a session is successfully concluded 
  5. Canceled
    * in the event that a session cannot simply be rescheduled

* Summary - Text Area (255)
  * A summary of all information about the session after it has concluded


### Related VisualForce Pages
There is no related visualforce page for this object

