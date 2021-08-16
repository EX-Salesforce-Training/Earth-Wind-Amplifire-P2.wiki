### Custom Field List
- Programming Languages - Picklist, Multi-select

### Purpose
The user object will be used both for employees and for customers, utilizing the Role Hierarchy as shown below:

* [Emperor (CEO)](#emperor)
  * [Dungeon King](#dungeon-king)
    * [Dungeon Lord](#dungeon-lord)
      * [Dungeon Master](#dungeon-master)
        * [Player](#player)
  * [High Mage](#high-mage)
    * [Black Mage (Developer)](#black-mage)
    * [White Mage (Administrator)](#white-mage)
  * [Tradesman](#tradesman)
    * [Goldsmith (Accountant)](#goldsmith)
    * [GuildMaster (HR)](#guildmaster)

### Structure
* Programming Languages - Picklist, Multi-select
  * only for 'black mage' role

### Emperor
#### Owner and CEO of the Travellers Tavern

### Dungeon King
#### Director of Operations for A realm
The Dungeon King will be responsible for creating campaigns

### Dungeon Lord
#### Regional Manager

##### Role:
The Dungeon Lord will be in charge of player assignment. They will follow up leads and ensure that players are well matched when assigning them to a dungeon master for the Campaign they purchased

### Dungeon Master
#### Ground-level employees, game runners
##### Role:
The dungeon master is responsible for running the game itself. They will control the settings, dialog, non-player characters, and plot.
Dungeon Masters will be expected to maintain proper scheduling, character assignment, and issue reports on player conduct.

##### Access Requirements:
* User (Player role)
  * only those directly under them
  * make notes about player behavior on profile -> perhaps on their associated contact instead
* Party
  * Only the party directly under them
  * DM notes
* Session
  * only the session belonging to their assigned DnDCampaign
  * full read/write/create access
* Character
  * only those characters created by themselves or their users
  * full read/write/create access
* DnDCampaign
  * Only the DnDCampaigns assigned to them
  * General notes
  * Summary
  * Next Session
  * Status

### Player
#### The customer
##### Role:
The Player is a customer-user created from a contact by the associated dungeon-lord of their region.
They must maintain payments in order to continue playing, as well as good behavior in games, player conflict caused by someone being inappropriate can reflect poorly on the business and effect long-term profits

##### Access Requirements:
* Character
  * full read/write/create permissions
  * ON THE Character Creation Kit Page ONLY

### High Mage
#### Head of IT

### Black Mage
#### System Developer
  * Programming languages custom field multi select picklist options:
    1. Python
    2. C
    3. C++
    4. C#
    5. Java
    6. Javascript
    7. Apex
    8. Visualforce
    9. HTML
    10. Ruby

### White Mage
#### System Administrator

### Tradesman
#### Head of Human Resources

### Goldsmith
#### Accountant
##### Role: 
Collecting payments and issuing bill reminders

##### Access Requirements:

### GuildMaster
#### Recruiter


### Related VisualForce Pages
There is no related visualforce page for this object
