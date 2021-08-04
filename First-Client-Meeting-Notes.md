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
