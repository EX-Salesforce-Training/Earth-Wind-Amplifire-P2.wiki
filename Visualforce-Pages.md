## Homepage
The homepage is a read-only publicly accessible page that will display the information about the current campaign, it will also feature a signup link to create new web-to-leads and a login page for existing customer-users
![homepage](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/blob/main/Images/homepage.png)

## player sign up
The player sign-up page will be generated from a web-to-lead layout, using fields set by the layout creator

## player profile page
The player profile page will be a read-only customer-user page that will display information based on the user's profile
it will feature a 'create new character' link to the character creation kit if the player has less than 5 characters
attempting to create a character by going straight to the page will result in an error
![PlayerProfilePage](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/blob/main/Images/PlayerProfilePage.png)

## party page
The party page will be a read-only customer-user page, only users associated with the party will be able to view it
it will feature links to both the campaign and the other players read-only pages
![PartyProfilePage](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/blob/main/Images/PartyProfilePage.png)

## character profile page
The character profile page will be a read-only version of the character creation kit, featuring all the information of the associated character
only the player and their associated players from a shared party may view this page
layout will be based on a dungeons and dragons fifth edition character sheet (seen below character creation kit)

## character creation kit
The character creation kit is a write-only version of the character creation kit, customer-user/players will be able to use this to create, but not edit, characters for their games.
layout will be based on a dungeons and dragons fifth edition character sheet
![CharacterProfilePage](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/blob/main/Images/CharacterProfilePage.png)


## campaign information page
The campaign information page will be a lean read-only page featuring the name of the campaign, the dungeon master, and the associated party
as well as a campaign description which will feature information from the previous session's notes, the next session's date and time, and the campaign's overall description
![CampaignInfoPage](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/blob/main/Images/CampaignProfilePage.png)


