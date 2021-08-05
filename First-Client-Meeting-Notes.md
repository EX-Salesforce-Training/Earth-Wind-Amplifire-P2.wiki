Gregory's Notes:

New Features
* Rating systems for players and dms
  * Dungeonlord alerts for low rating dms
  * Email low rating dms
  * (Bonus) Freeze a dm if they get really low
* Add a subscription model
  * Alerts for nearing end of subscription and credit card charges
* Add functionality to calendars
  * Show dms and players their next session
  * Have subscription charges show up here as well
  * Workflow rules for reminder emails
Visual Force -> Aura Component
* Focus on the customer facing components
  * Player Info page
  * Party Page
  * Player Sign-Up page
  * (bonus) Campaign page
Possible Deployment Issues
* Any auto-response rules, escalation rules, assignment rules
  * Change email before deploying
* Any email templates
  * Change email before deploying
* On a fresh playground
  1. publish org
  2. enable metadata api
  3. should be able to deploy now
Other Issues
* regiontriggerhandler 
  * Has a commented out section for testing; reenable
  * Throws errors if select a region without a realm
    * Adjust logic
    * Or make a flow wizard that requires a realm before asking for a region
* Possible issues with party pricebooks having insufficient access error if they have the wrong ownerid
* partypagetest last system.assert with characters failing
* StarQueue need to adjust email in metadata
Improvements
* PlayerPage
  * Add a delete fn
  * (Bonus) Add some other fns

Zack's Notes:

What features do you want implemented?

* Rating system for players and DMs based on their quality
  if their score low enough -- alert their superior with an email
  email a player if their conduct hasn't been great
  freeze a user if their score is sufficiently low
* subscription model based on price book, affected regularly
* separate queues for circumstances of campaign
  * users are placed in a queue depending on region for quest
    separate queues for homebrew campaigns / dnd module campaigns
    in addition (+)
* implementing calendar functionality
  * dates for the next session
  * subscription charge dates
  * workflow rule to remind people when their next session is coming up

what might we need to know about the org to implement them?
* Change metadata before deploying
  * Autoresponse rules need to be 
  * email templates 
* character creation page
  * uses callout service 
  * test for this fails on a null, needs to be updated to handle this

Are there any features in particular that you'd think would be good candidates for migration
to an aura component?

* Player signup page
* Player information page
* Party page, party their in, parties they have access to
* Campaign page (might be redundant)


Are there any deployment issues that might come up?

* Could not pull pricebooks, rather than deploying directly
import with the wizard / data import tool

* Will not be able to deploy to a fresh org, need to change the
org type by creating a site b/c user permissions have to be set
automatically

* enable metadata API

What are some roadblocks we might run into when working with your data?

* RegionTrigger - realms + regions, prevents you from selecting a realm
that's not in that specified region, callout to the trigger handler
has been commented out for testing, uncomment it

* Pricebooks issues with imports because of access control + visibility
  * Linked to an owner ID that didn't exist on the fresh org

Are there any tweaks / bugs that need to be fixed before we start?

* RegionTrigger, try to select a region but not a realm it will throw a
boat load of errors, may want to make the realm selected first and then
the region

* One test that didn't work properly, partyPageTest, tests the ability to
select a single party based on what you click and get info on that party,
the final System.Assert at the end that can never turn out to be true

Any existing processes / flows/ processes / triggers that we should be aware of   when implementing anything?
* star queue, under Jacob's name, needs to be updated to a new name
