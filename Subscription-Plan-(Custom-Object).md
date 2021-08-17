# Custom Field List
* User - Lookup Relationship, User standard object
* Product - Lookup Relationship, Product standard object
* Cancelled Subscription - Checkbox
* Expiration Date - Date

# Purpose
The subscription plan custom object is used to link a user to a Product, the actual plan, offered by the client. Presently, the aura component that supports this object expects either "Annual Subscription" or "Monthly Subscription" to be two subscription plans available to users of the experience site, although more can be added. The subscription plan trigger ensures that each subscription plan has a unique user so that no user can have two separate subscription plans at once. Two flows as well as a workflow rule have been created to support the subscription plan. The workflow rule notifies a user via email exactly one week (7 days) prior to their subscription plan expiring, using the expiration date field on the subscription plan to ensure this. One flow, the Subscription Plan Automated flow, is used to check daily whether a subscription needs to be renewed. It checks this by ensuring that the subscription is not cancelled, and then if the expiration date on the subscription plan is today's date, it updates the expiration date on the subscription plan. The other flow sets up a new expiration date for a subscription plan once it's created, either one month from the date of creation, or one year from the date of creation, depending of the product selected to be related to this subscription plan.

# Record types
There are no unique record types for this object

# Page Layouts
There is one page layout specified for this object

1. Subscription ID
2. User
3. Product
4. Expiration Date (Read-Only)
5. Cancelled Subscription

# Structure
* Subscription ID
  * Standard incrementing number ID to uniquely identify a subscription plan, of the format SUB-{0000}.
* User
  * Lookup for the user who is associated with this subscription plan.
* Product
  * Lookup for the product associated with this subscription plan, either a monthly or annual subscription.
* Expiration Date
  * The date this subscription expires, upon the arrival of this date, this field will either be updated or deleted by the scheduled flow depending 
    on whether "Cancelled Subscription" is checked or not.
* Cancelled Subscription
  * A checkbox that allows users to mark whether they want their subscription to end on the specified expiration date or not. Users cannot delete 
    their subscription plan prior to this date, as all sales are final.

# Related VisualForce Pages
There are no visualforce pages associated with this object

# Related Aura Components
 * CreateSubscriptionPlan