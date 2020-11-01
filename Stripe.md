https://dashboard.stripe.com/test/connect/accounts/overview



Part 1: signing up
The user clicks a button that says “Create stripe account”
Then the user is redirected to Safari, where they create a stripe account. In the URL, we pass a STATE parameter, which is unique to the user
Afterwards, stripe hits our URI with the STATE and an AUTH CODE
We use the AUTH CODE and POST it to Stripe, and get in return an ACCESS TOKEN
We store the STATE: ACCESS TOKEN mapping in our database
We invoke a custom URL from the web app, which redirects the user to deeplink back into our app
https://stackoverflow.com/questions/19865625/how-to-use-stripe-connect-in-an-ios-app


Part 2: Creating a transfer
When an agent resolves a question, we should immediately (or after a certain period of time / verification time) transfer $ to their account
For example, if an agent solves a question, we should move money from the Stripe Balance (our money) to the Connected Account for the Agent’s balance. Like $2 move from Balance to their balance
To do this, need to create a separate transfer from a charge
https://stripe.com/docs/connect/charges-transfers


Part 3: Metered billing
When a question is resolved, we should add 1 to the account of the company. That way, we charge them at the end of the month for this 1 resolution
To do this, the company will be set up to have metered billing
https://stripe.com/docs/billing/subscriptions/metered-billing


Part 4: cashing out
We need to provide a user a way to cash out their balance. I think this should be by launching the Stripe Express page in a webview, and allowing them to sign in etc

Part 5: payments
We can set it up so that the company automatically get billed at the end of the month. This is done thru Stripe


-------

CUSTOMERS

Bonobos
Listed as CUSTOMER in Stripe
Is SUBSCRIBED to a PRODUCT
PRODUCT = bonobos customer support
SUBSCRIPTION = $3 per item, charged monthly
Receives an INVOICE once per month
Part of the subscription


AGENTS

Colin
Listed as CONNECTED ACCOUNT in Stripe


MECHANICS

When a question is marked as resolved
GET
agentID’s stripe account #
Company’s customer account #
TRANSFER $2 to CONNECTED ACCOUNT of agent
CREATE A USAGE RECORD for the CUSTOMER (e.g. bonobos)

When an agent wants to withdraw their money
Create a PAYOUT in stripe
Get the agent’s BALANCE
https://stripe.com/docs/api/payouts/create


Get subscription id
Use the subscription name and 
https://stripe.com/docs/api/subscriptions/retrieve
