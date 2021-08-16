### Custom Field List
- Region Name - Text
- City, Text(40)
- Dungeon Lord, Lookup relationship, User Standard Object
- Realm - Lookup relationship, Realm custom object
- State - picklist

### Purpose
A region is the maximum area within a realm that players may meet to play
no players may be setup with games outside their realm

### Record Types
No additional record types are needed

### Page Layouts
The Default page layout is sufficient

### Structure
* Region Name - Text
  * Region names will be determined by the Dungeon king belonging to the Realm where the Region is located

* City, Text(40)
  * The city the Region is centered on, may include "greater city area" and partially or wholly include other nearby cities
  * should be the name of the largest city in the region

* Dungeon Lord, Lookup relationship, User Standard Object
  * The Dungeon Lord in control of the Region
  * The Dungeon Lord is responsible for following up leads, creating opportunities and customer-users
  * The Dungeon Lord is responsible for creating DnDCampaigns, assigning characters and DMs

* Realm - Lookup relationship, Realm custom object
  * The realm which the region belongs to

* State - picklist
  * The state that the Region is located within
  * must be one of the states within the region multi-select picklist

### Related VisualForce Pages
There is no related visualforce page for this object

