See this google doc: https://docs.google.com/document/d/1jfFSFpg4Hv5WQPYMKCu3H9DpXSN-KRwHAiRLIyezu1c/edit?usp=sharing

Who would buy the business?
May be attractive to other part-time employers like uber, as a way to add college students into the ecosystem and upsell them into working for uber, postmates, etc



Competitors
Full solution (Business process outsourcing)
Simplr.ai
Note Simplr is running a CX Life thing where they bring together top CX reps from a bunch of different businesses and get them to talk together. We should do something similar
Modsquad
https://www.zendesk.com/blog/need-customer-service-bpo/
Software
https://www.helpscout.com/75-customer-service-facts-quotes-statistics/
Zendesk
A shitload of other ones



Growth opportunities
Order conversion increased 30% with chat bot
https://www.zendesk.com/resources/live-chat-benefits/
Zendesk has the pitch here for all their stuff
https://support.zendesk.com/hc/en-us/articles/360022364713
Same with this company: estimate 5-10% of monthly traffic will live chat
https://www.comm100.com/blog/live-chat-agent.html
Also they think an agent can handle 2-3 live chats at once


Rules for resolving questions
If a question is resolved by the agent
Agent must confirm they solved the question
Agent must confirm they asked the user if there was anything else?
Agent must categorize question, provide feedback for improving
If a question hasn’t been responded to by a user in 2 days
If a question can’t be resolved by the agent bc they’re stuck
Need a mechanism for transferring the user to another representative



Notes for operating at scale
Can easily scale up staff to meet demand changes
Need to know how many companies each agent should be trained on in order to prepare for scale increases
Need mechanism for paying more $ to agents in response to scale demands
Should be able to answer some questions via automation 


------------- Shopify integrations ----------------
Order (link to documentation)
Close an order, and reopen a closed order
Cancel an order
Delete an order
Update an order (email address, phone number, shipping address) or add a note to an order (link)
Refund (link)
Create, calculate, get refund
Fulfillment (link)
Track fulfillment, fulfillment event etc
Fulfillment events (link) show where the item is as it’s being shipped


Scenarios:
A user complains that their item hasn’t arrived. You need to track the status of the order and figure out where it is
A user wants to update the shipping address for their order. You need to figure out whether the item has shipped, and then change the address if so. 
A user wants to update payment method for their order. You need to cancel their order and send them a link to the same order to update their payment info. Or, you need to have the user log in 

Scenario:
A user forgot their shopify password for a certain app. They need to log in again to get their pw.
The agent SHOULD NOT have access to the user’s password. This should be handled by the store



-------------- Things I need ----------------
- blog posts (see ted talk by kathryn minshew)
- guesstimate on how many tickets per orders to antifcipate
- guess on what kinds of questions most users will ask
- clear rules for onboarding a new company
- clear rules for onboarding a new agent
- clear rules for what scenarios we will cover and which ones we wont
- a way to enable only some shopify integrations depending on the client






--------------- Things that need work -----------------
- Reset the DynamoDB tables so that they are the right schema
- Add @subscription for realtime updates
- integrate dynamoDB calls to the ios app
- figure out stripe accounts.. How to get a user to upload SSN? How would they cash out their balance? How would we know their account ID?
- ios notifications
- authentication needs to be integrated
- Lex UI? Need to talk with alden and spec it out
- wordpress + authentication and hosting a webpage?
- how to pass parameter to filter quicksight dashboard
- how to join emails together based on sender and title? / how to title emails?
- reporting.. Need to build our own dashboard
- acquire initial customers
	- need marketing pitch
	- need airtable deck of 10 prospects
	- need a website

Later:
Email integration.. How to actually capture data from their email addresses?
AI.. how to automate tasks to the point that the agents aren’t needed?
Autoresponses.. How to allow companies to set their auto responses? 
3rd party integration.. Helpshift, zendesk, etc, shopify, amazon etc
Chat widget
Become central outsourcing hub for customer service (all modalities, integration with different existing services), accounting, taxes, scheduling / secretary, cleaning?, customer acquisition (outbound phone calls), 



--------------- How to query shittily but cheaply -----------------
On the “All questions page”
Query OpenQuestionsIDsTable for a list of all of them (need to delete from this table when a question is picked up)
With each one, run a GET on the QuestionsTable to get the actual question.. Only add it to the table if it’s unread, if the user has permission, etc

On the “My questions page”
Query UserIDOpenQuestions table for the specific userID, get an array of open question IDs


**this will be fucked.. Going to try using CodeMentor to get help




---------------------------------------------------------------------
Stripe integration


------------------------ GENERAL IDEAS ------------------------
Bench is selling outsourced accounting + software
https://bench.co/blog/accounting/startup-accounting/
They have articles about how to do your accounting.. And then they recommend using bench at the end if you don’t have time to do them yourself
Actually pretty helpful and probably helps your SEO on google





------------------------ STRIPE ------------------------
Stripe stuff.. For connect, top ups
https://stripe.com/docs/connect/top-ups
Need to be on manual payout schedule



------------------------ BANKING AND ACCOUNTING ------------------------

Bench recommends tracking:
Runway (cash on hand vs. monthly spend)
Profit margin (% of each dollar that is profit)
Where are my customers?
Who are my customers? (are there top 2 generating 80% of revenue)
Where / who are my vendors (agents)? (again.. Are there 2 generating 80% of revenue)

Taxes + Independent contractors
Filing 1099.. If they made $600 or more in a year
Need to fill out a W9 when starting their employment contract (try to collect this data when onboarding)
https://www.irs.gov/businesses/small-businesses-self-employed/forms-and-associated-taxes-for-independent-contractors

Starting an LLC
Need an operating agreement
https://www.lawdepot.com/contracts/llc-operating-agreement/

Finding a bank account
https://www.sba.gov/business-guide/launch-your-business/open-business-bank-account

Stripe Atlas for starting business
https://dashboard.stripe.com/atlas
500 onetime setup fee
Set up as LLC
Not sure of the benefits here..??


What do I need accounting for?
Revenues
Track the number of tickets resolved, to charge each business monthly (STRIPE)
Costs
Track the amount of time worked by employee, to pay employee (STRIPE)
Track the number of tickets resolved per agent, to pay each agent (BANK)
Track the costs incurred by doing business (AWS, Stripe, iOS developer, accountant, incorporation fees, bank fees etc) (BANK)
Taxes
Track revenue and costs of business to build an income statement
Raising money
Track assets, liabilities, owners’ equity (BANK)




------------------------ PUSH NOTIFICATIONS ------------------------
IOS push notificaitons
https://www.raywenderlich.com/8164-push-notifications-tutorial-getting-started



Embedding quicksight in a website
https://aws.amazon.com/blogs/big-data/embed-interactive-dashboards-in-your-application-with-amazon-quicksight/
https://medium.com/zenofai/how-to-embed-quicksight-dashboards-in-your-web-application-d8f7043e59b7


------------------------ WEBSITE STUFF ------------------------


Public facing Website
Describes the service
Has a contact us page
Has a case made for using the service
Pricing info?





Private dashboard website
Login page
Way to see your personalized dashboard




Sales
EventBrite: seattle indie game hackers
https://www.eventbrite.com/e/seattle-indiehackers-brewery-meetup-tickets-82918789331?aff=erelexpmlt
https://www.eventbrite.com/e/seattle-indies-holiday-party-2019-registration-76491386797?aff=erelexpmlt
Mockups of how the chat widget could work
Show this to some Co’s on the site
Simplr businesses.. Seem to be pretty large (100MM??) 
https://www.simplr.ai/reviews-customer-stories/anine-bing-customer-review





Need some marketing materials
Could be an example of how a customer service page should be structured
Background on me and alden
How we can cut your costs
How we can integrate with your service
Mocks of the app and how our agents use it





