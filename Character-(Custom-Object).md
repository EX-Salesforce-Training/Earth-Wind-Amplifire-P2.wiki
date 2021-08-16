### Custom Field List
- Character Name - Text
- Class - Picklist
- Level - Number (2, 0)
- Background - Picklist
- Race - Picklist
- Alignment - Picklist
- Player - Lookup relationship, User standard object
- Experiance - Number (16,0)
- Inspiration - Checkbox
- Hit Points - Number (16,0)
- Dead - Checkbox
- Equipment - Text Area (255)
- Personality - Text Area (255)
- Ideals - Text Area (255)
- Bonds - Text Area (255)
- Flaws - Text Area (255)
- Features and Traits - Text Area (255)
- Backstory - Text Area (255)
- Languages - Picklist (multi-select)
- Items - Text Area (255)
- Strength - Number (2,0)
- Intelligence - Number (2,0)
- Dexterity - Number (2,0)
- Constitution - Number (2,0)
- Charisma - Number (2,0)
- Wisdom - Number (2,0)
- Party - Lookup relationship, Party custom object
- General Notes - Text Area (255)

### Purpose
The character sheet dictates everything about the character within the game, giving the player and DM a reference sheet for the in-game abilities, lore, and background.
The character sheet needs to be createable by the player (limit 5), such that they can maintain their own character sheets, players should not be able to edit character sheets to prevent cheating, such as changing the available HP at the last minute

### Record Types
No additional record types are needed

### Page Layouts
The Default page layout is sufficient

### Structure

* Character Name - Text
  * The fictional name of the character NOT THE PLAYER

* Class - Text (80)
  * Determines the abilities of the character
  * uses an external selection list from http://www.dnd5eapi.co

* Level - Number (2, 0)
  * level of the character, how strong they are
  * used to determine abilities

* Background - Text (80)
  * Information related to chararacters story and history
  * uses an external selection list from http://www.dnd5eapi.co

* Race - Text (80)
  * determines some of the abilities of the character
  * uses an external selection list from http://www.dnd5eapi.co

* Alignment - Text (80)
  * determines the overall behavior of the character
  * uses an external selection list from http://www.dnd5eapi.co

* Player - Lookup relationship, User standard object
  * the player actively controlling the character
  * not a master-detail since characters can be created by the DM as well and reassigned to new players

* Experiance - Number (16,0)
  * used to calculate the player level
  * not strictly nessesary, player level can be set arbitrarily using 'milestone' leveling

* Hit Points - Number (16,0)
  * maximum damage a player-character can take before needing to roll death saves

* Dead - Checkbox
  * used if the character is un-alive
  * dead characters may be revived or removed from the game at the DM's discression

* Equipment - Text Area (255)
  * A list of items the player has that may not be used to determine stats

* Personality - Text Area (255)
  * additional information related to character behavior

* Ideals - Text Area (255)
  * additional information related to character behavior

* Bonds - Text Area (255)
  * additional information related to character behavior

* Flaws - Text Area (255)
  * additional information related to character behavior

* Features and Traits - Text Area (255)
  * class/race related information that alters skills

* Backstory - Text Area (255)
  * information about where the character comes from

* Languages - Text Area (255)
  * information about world-related languages the character speaks

* Strength - Number (2,0)
  * determines the character's total strength with regards to related skills

* Intelligence - Number (2,0)
  * determines the character's total Intelligence with regards to related skills

* Dexterity - Number (2,0)
  * determines the character's total Dexterity with regards to related skills

* Constitution - Number (2,0)
  * determines the character's total Constitution with regards to related skills

* Charisma - Number (2,0)
  * determines the character's total Charisma with regards to related skills

* Wisdom - Number (2,0)
  * determines the character's total Wisdom with regards to related skills

* Party - Lookup relationship, Party custom object
  * The party that the character belongs to

* General Notes - Text Area (255)
  * Notes the DM might want to include about how the character fits into the story
  * Visible to the DM only


### Related VisualForce Pages
There is no related visualforce page for this object
