# Objects

## Campaign
_A D&D game, typically taking place over the course of an extended period of time, divided into Sessions. A Campaign is led by a Dungeon Master, and is played with Players._
- Campaign ID (number) [record, auto-generated]
- Campaign name (text) [required]
- Dungeon Master (lookup from Dungeoneer) [required]
   - Filter criteria: The Dungeoneer's Role must be set to Dungeon master
- Status (picklist)
   - Values are: New, In Progress, Idle, Canceled, Finished
- Party (lookup from Party) [required]
- Region (lookup from Region) [required]
- Realm (lookup from Realm) [required]
- General notes (Text Area, long)

This object has two record types: Online and In-Person. For an Online campaign, an additional field: URL (text). For an In-Person campaign, the unique field will instead be: Location (text area).

## Character
_When in a campaign, a Player creates a Character to represent themselves. These characters come with certain stats, as well as certain properties in accordance with standard D&D rules._
- Character name [record]
- Race (picklist) [required]
   - Picklist values are: Dragonborn, Dwarf, Elf, Gnome, Half-Elf, Halfling, Half-Orc, Human, Tiefling (you can totally add more if you'd like!)
- Class (picklist) [required]
   - Picklist values are: Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard
- Strength (number)
- Constitution (number)
- Dexterity (number)
- Wisdom (number)
- Intelligence (number)
- Charisma (number)
- Used by (lookup from Player) [required]
- In Party (lookup from Party)
- General notes (Text Area)
- Dead? [Checkbox]
   - If this is checked, this character is dead! We will add a flow later, which will remove them from the party.


## Dungeoneer
_The employees of D&DU. They come in many different types._
- Employee ID (number) [record, auto-generated]
- First name (text) [required]
- Last name (text) [required]
- Username (text) [required]
- Role (picklist)
   - Values are: Dungeon Master, Dungeon Lord / Lady, Dungeon King / Queen, Guildmaster, Goldsmith, Tradesman, Black Mage, White Mage, High Mage, Emperor
- Operates in Region (lookup from Region)
   - This field should only show up if Role is set to Dungeon Master. We can use Dynamic Fields to make this field invisible, if the requirements are not met.
- Operates in Realm (lookup from Realm)
   - This field should only show up if Role is set to either Dungeon Master or Dungeon Lord / Lady. Again, we can use Dynamic Fields to make this field invisible if the requirements are not met.
- Programming Languages (picklist, multi-select)
   - This field should only show up if Role is set to either Black Mage or High Mage. Use Dynamic Forms.

## Party
_A collection of characters. A party is the collective name for a group of Characters in a Campaign._
- Party name [record]
- Realm (lookup from Realm)
- Region (lookup from Region)

## Payment Info
_A collection of credit cards used by players. This is very sensitive info, so most profiles can't even see it._
- Payment info ID (number) [record, auto-generated]
- Credit card type (picklist) [required]
   - Values are: Visa, MasterCard, Amex
- Credit Card Number (number) [required]
   - Use a validation rule to make sure it follows the format of the specified card.
- Expiration Month (MM) (Number) [required]
- Expiration Year (YYYY) (Number) [required]
- CVV (Number) [required]
- Used by (Number) [required]

## Player
_The people who play D&D, and our "customers."_
- Name (text) [record]
- Username (text) [required]
   - Validation Rule: No profanity!
- Email (email) [required]
- Region (lookup from Region)
- Realm (lookup from Realm)
- Queue (lookup from Queue)
   - If a player is in a queue, fill this in. Otherwise, leave it blank.

## Queue
_A collection of players. They aren't in a campaign yet, but once enough people are added, the queue will be closed, and these people will be put into a campaign together. The Dungeon Lord of a region assigns Dungeon Masters to each queue._
- Queue ID (number) [record, auto-generated]
- Realm (lookup from Realm) [required]
- Region (lookup from Region) [required]
   - Filter criteria: A region's realm must be equal to the realm selected in this queue.
- Closed?
   - Click this when there are enough players in this queue, and it can be closed. We will attach a Flow to this later on.

## Realm
_The jurisdiction of a Dungeon King / Queen. A Realm is a collection of Regions, which are each led by a Dungeon Lord. The Dungeon King / Queen is in charge of allocating financial resources to each Region based on demand._
- Realm name (text) [record]
- DK/Q in Charge (lookup from Dungeoneer) [required]
   - Filter criteria: The Role of this Dungeoneer must be set to "Dungeon King / Queen."
- Includes State(s) (picklist, multi-select)
   - The picklist values are just the 50 states.

## Region
_The jurisdiction of a Dungeon Lord / Lady. A Region contains multiple Dungeon Masters, which the Dungeon Lord assigns to queues, which will later turn into campaigns. A collection of Regions forms a Realm, which is headed by a Dungeon King / Queen._
- Region name (text) [record]
- DL in Charge (lookup from Dungeoneer) [required]
   - Filter criteria: The Dungeoneer selected must have their Role set to Dungeon Lord / Lady.
- In Realm (lookup from Realm) [required]
- City [Text]
- State [Picklist]
   - The picklist values are just the 50 states.
   - Filter criteria: the state must be included in the "Includes States" field of that Realm.

## Session
_A session is a single instance of the Dungeon Master meeting with Players and finishing a single game of D&D. A Campaign often has multiple Sessions._
- Session ID (number) [record, auto-generated]
- Campaign (Master-Detail from Campaign)
- Session Date/Time (Date/Time)
- Session Number (Number)
   - **This is different than Session ID.** While Session ID automatically counts every Session in the database, Session Number is manually inputted, and only counts Sessions for a given Campaign.

## Transactions
_Whenever someone pays for something, it creates a Transaction. There are probably better ways to keep track of this using SalesCloud, but for now we can leave this object here._
- Transaction ID (number) [record, auto-generated]
- Payment Method (lookup from Payment Info) [required]
- Amount paid (Currency)
- Date paid (Date)
- Notes (Text area)