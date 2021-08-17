# Travellers Tavern Design Document

## Standard Objects:
### [Campaign ](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Campaign-(Standard-Object))
### [User](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object))
### [Lead](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Lead-(Standard-Object))
### [Contact](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Contact-(Standard-Object))
## Custom Objects:
### [DnDCampaign](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/DnDCampaign-(Custom-Object))
### [Character](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Character-(Custom-Object))
### [Session](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Session-(Custom-Object))
### [Realm](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Realm-(Custom-Object))
### [Region](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Region-(Custom-Object))
### [Party](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Party-(Custom-Object))

## ERD:
![ERD image](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/blob/main/Images/TravellersTavernERD.png)

## Role Hierarchy:

* [Emperor (CEO)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#emperor)
  * [Dungeon King](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#dungeon-king)
    * [Dungeon Lord](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#dungeon-lord)
      * [Dungeon Master](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#dungeon-master)
        * [Player](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#player)
  * [High Mage](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#high-mage)
    * [Black Mage (Developer)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#black-mage)
    * [White Mage (Administrator)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#white-mage)
  * [Tradesman](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#tradesman)
    * [Goldsmith (Accountant)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#goldsmith)
    * [GuildMaster (HR)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object)#guildmaster)

## User Interface
* Page layouts
  * DnDCampaign
    1. Online
    2. In Person
* Record Types

* List Views
  * Player queues
    1. Should be divided up by region
    2. additional queue for all players if 'available for online' is checked
  * Lead queues
    * leads should be divided up by region
* Dynamic Forms

## Triggers
* region
  * if region state not in realms state multi-select picklist return error

## Process Automation
* Workflows
  * Subscription Plan
    * Send Email Notification
      * sends an email alert to a user when their subscription plan is about to expire
  * User
    * Player rating is too low
      * sends an email alert to all dungeon masters when a player's rating is too low
* Processes
* Approval Processes
  * new players should be sent for approval to the Dungeon King in charge of the realm
* Flows
  * Subscription Plan
    * Subscription Plan Scheduled
      * deletes or updates a subscription plan's expiration date if it is near expiration
    * Subscription Plan Update
      * set an appropriate expiration date on a subscription plan when it is created
* Validation rules
  * no profanity in usernames

## Sales & Service Cloud
* Assignment rules
  * when player first signs up create lead (web-to-lead)
* Auto-response rules
  * when player signs up send email
  * when player is setup with party
  * session date reminder
* Escalation rules
  * when the player signs up have dungeon lord follow through to create a contact and require payments before customer-user is made
* Campaigns
* Products
  * one time fees + monthly subscription
  * Pay per campaign
  * pay per session
* PriceBooks
  * online is cheapest option
  * each region has different price available

## Experience Cloud Site
* Visualforce Pages
  * Homepage
  * player sign up
  * player profile page
  * character profile page
  * character creation kit
  * campaign information page
* Apex controllers & extensions
  * player sign up controller
  * player profile controller
  * party profile controller
  * character creation controller
  * character profile controller
  * campaign information controller
* Aura components, associated apex classes
  * WebToLead
    * WebToLeadController
  * CreateSubscription
    * CreateSubscriptionController
  * ErrorModal
  * SuccessModal
  * party
    * partyController
  * PlayerComponent
    * PlayerAura
  * dmAlertRatingLow
    * playerAlertAura
* Aura Events
  * closeModal
* triggers
  * Subscription Plan
    * Ensure unique user for each subscription plan
* additional apex code
  * 
* Testing requirements

## Actionable Reports
* basic reports
  1. report on number of leads
  2. report on number of opportunities
  3. report on number of players
  4. report on players by region/realm
  5. report on DM campaign finish rate (total campaigns run / campaigns w/status 'Finished')

* complex reports
  1. what's the average lead to player throughput for the company over time
  2. what regions have the best lead to player throughput
  3. what pricing models have the best lead to player throughput
  4. what regions have the best player retention




