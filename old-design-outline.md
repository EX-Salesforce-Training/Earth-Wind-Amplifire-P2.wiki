###############

# assignment rules < 
- dm with least number of games selected for new campaign
- <- check for options



# auto-response rules
- when player signs up send email?
- when player is setup with party
- session date reminder

# escalation rules
- when player signs up beg for money?
- when player is setup with party ask for more money

# campaigns < 
- 'curse of strahd' < 
- when new DnD modules drop, start campaign over projection of profits

# products < 
- one time fee + monthly subscription
- buy in per campaign
- buy in per session

# pricebooks
- online is cheapest option, regions have diff prices

###############

# actionable reports and dashboards
- 1. report on number of leads
- 2. report on number of opportunities
- 3. report on number of players
- 4. report on players by region/realm
- 5. DM finished campaigns

- what's the average lead to player throughput for the company over time
- what regions have the best lead to player throughput?
- what pricing models have the best L2P throughput?
- DM statistics vs player retention

###############

# trigger:
- if region state not in realms state multi-picklist return error

# validation rule:
- no profanity in usernames

###############

# dungeon master new feilds:
- available for game checkbox

# player new fields:
- available for online checkbox

# player queues:
- region1
- region2
- region3
- online --- list view:
- sum(regions) filter: online availible

###############

# party page
- only displays living characters (link to char profile)
- players (link to player profile, read only if not cur user)
- dungeon master
- campaign name (link to campaign page)
- contact info

# player signup page/player profile page
- create player object (contact??? lead???)
- login page checks login, validates, and then returns writable information, if logged in can view other pages cannot write over them
- players must have restricted access
- login portal

# character creation kit
- Have all feilds available for DnD character
- include option to randomize or enter by hand
- associated player link

# campaign page
- campaign name, story, associated party(link to party page)
- dungeon master
- presious session info displayed 'last time on DBZ'
- next session if planned: date/time

# 4 feature pages min:
- a visualforce page
- an apex controller
- testing coverage
- declarative customization

 sales & service cloud

 assignment rules < 

 auto-response rules < when player signs up send email?

 escalation rules < when player signs up beg for money?

 campaigns < 

 products < 

 pricebooks < online is cheapest option, regions have diff prices

 actionable reports and dashboards

 custom style - uniform accross platform

 css

 slds

 clone branch of repo for demo

 push customization to fresh org

 each member showcase their feature set


