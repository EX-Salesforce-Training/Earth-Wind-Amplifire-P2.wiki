# Objects
## Transactions- 
- Transaction ID (Record, autogen, trans- {0000})
- Amount Paid (currency)
- Date Paid (Date)
- Notes (text area)

## Payment info
- Payment info ID (record autogen, payment- {0000})
- Credit card type (picklist) [Visa, Mastercard, Amex, Discover]
- Credit card number (number)
- Expiration month (MM, Number)
- Expiration year (YYYY, number)
- CVV (Number)

## Character
- Character Name (record, text)
- Race (Picklist) [Dragonborn, Dwarf, Elf, Gnome, Half- Elf, Halfling, Half- Orc, Human, Tiefling]
- Class (Picklist) [Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard]
- Strength (Number)
- Constitution (Number)
- Dexterity (Number)
- Wisdom (Number)
- Intelligence (Number)
- Charisma (Number)
- General Notes (Text Area)
- Dead? (Checkbox)

## Party
- Party Name (Record, text)

## Campaign
- Campaign ID (Record, Autogen, campaign- {0000})
- Campaign Name (Text, required)
- Status(picklist) [New, In Progress, Idle, Canceled, Finished]
- General Notes(Text area)
- Next Session (Date/time)
- Location (Text)
- URL (Text)

## Realm
- Realm Name (Record, text)
- Includes States (multi- select picklist) resource: states.txt

## Region
- Region Name (Record, text)
- City (text)
- State (picklist) resource: states.txt

## User (standard object)
- First Name (Text, Required) (enter "AAA-not you" in the formula feild when prompted)
- Last Name (Text)
- Username (Text, required) (enter "AAA-not you" in the formula feild when prompted)
- Email (Email)
- Programming languages (Multi-select picklist) [Python, C, C++, C#, Java, Javascript, Apex, HTML, Ruby]

## Session
- Session ID (Record, Autogen, session- {0000})
- Session Date/Time (Date/time)
- Session Number (Number)

# Relationships:
## Transactions
- Payment Method Used -  Payment object
- Used By -  User object

## Payment Info
- Used By -  User Object

## Character
- Used By -  User Object
- In Party -  Party Object

## Party
- Realm -  Realm Object
- Region -  Region Object

## Campaign
- Party -  Party Object
- Region -  Region Object
- Realm -  Realm Object
- Dungeon Master -  User Object

## Realm
- DK in Charge -  User Object

## Region
- DL in Charge -  User Object
- In Realm -  Realm Object

## Session
- Campaign -  Campaign Object (Master- Detail)



