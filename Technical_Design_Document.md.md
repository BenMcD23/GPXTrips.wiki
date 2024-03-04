# 1. Description of the Problem
_Give a brief (one paragraph) summary of the problem you are solving. Work to keep away from technical detail. Try instead to talk about this in terms of the problem as it pertains to your customers. At the end of reading this document, any team member should be able to understand the problem, how you intend to solve it, and who are the stakeholders._

## Stakeholder 1 - User
We need the design a system where end users can create an account and login. They then need to purchase a subscription to use the services.

The user can then upload GPX track files, which are then saved to their account. The user can then map these GPX tracks on a map.

The user can also add other users as friends and then map their friends uploaded GPX tracks.

## Stakeholder 2 - Manager/Owner
The manager account must be able to access their own separate manager page(s). 

One page is where the manager can display info about revenue, this includes past revenue and future estimated revenue.

There is also another page, where the manager can look at the current user’s accounts, look at data tied to those accounts and do actions on the accounts. (THIS BIT MIGHT NEED TO CHANGE)


# 2. Solution Requirements
_Briefly describe what is required of a solution which addresses the problem. Try to steer clear of the how (implementation detail) and concentrate on what is required any solution in order to address the problem outlined above._

## Stakeholder 1 - User
We need to create a web application, this application allows users to register an account. The users can then login and purchase a plan to use the website.

While the user hasn’t purchased a plan, the purchase plan page is the only page the user will be able to access other than the login and register page.

After the user has purchased a plan, they can upload GPX track files and map them on the map. They can display multiple tracks on the page at the same time, including their friends’ tracks.

On a user profile management page the user can change/cancel their subscription, add friends (other stuff this page will do, don’t know fully yet).

## Stakeholder 2 - Manager/Owner
This section can only be accessed by 1 individual account.

There will be a page where the manager can displays statistics such as the revenue between the managers selected dates and the future estimated revenue.

On another page, the manager will be able to access individual accounts and perform actions on the accounts, such as edit their details or delete the account entirely. (MIGHT CHANGE)

## General
Another requirement is security. Security needs to be ensured for the user’s protection and our protection as a paid product.
(ADD MORE?)

# 3. Out of Scope (Non-goals)
_Explicitly call out what is not in scope (Sometimes articulating what you are not going to do is an easier way to define scope than to talk about what you are going to do.)_

(GOING TO ADD THIS LATER, SEE WHAT WE ADD THAT WASNT IN THE BACKLOG/BRIEF)

# 4. Assumptions
_What are you assuming will be true or in place to make your solution successful?_

(IDK, DELETE THIS BIT?)

# 5. Solution
_Your solution goes here._

_Start by including a high level diagram and decompose from there. Please diagram (where possible) how your solution interacts with other subsystems and services (including sequence diagrams for complex interactions)._

_Aim to answer:_

_What are you going to deliver?_
_What are your upstream and downstream dependencies?_
_How does it fit in to the broader service?_
_How will it scale?_
_What are the limits of your solution?_
_How will you ensure fault tolerance and quick recovery after failure?_
_How might your solution evolve to meet future requirements?_
## Component Diagram
![UML Component Diagram](https://ucarecdn.com/e9c7c315-fcea-4dda-abfb-c49839470066/-/preview/764x566/)
## Implementation Diagram
![UML Implementation Diagram](https://ucarecdn.com/77bf31ae-d668-4dfe-8d43-2c263950cd44/-/preview/654x261/)

The manager view is displayed by logging in with the manager login.

(MAYBE ADD SEQUENCE DIAGRAM)

The solution is a web-based solution. We are using flask to build the web application, with a SQL-alchemy database.

We aren’t sure about the scalability of the application. The database will most likely be the main bottleneck to scale the system. We believe that the system will be able to handle at least a few thousand users, but in the future, we may have to consider migrating the database to a more efficient system if our user base grows.

Now there are some limits to the solution. Such as the user friending system doesn’t allow the user being friended to accept or deny it. So, when a user adds another user they can see all their uploaded tracks, with no restriction.

To ensure quick recovery after faults, we are unit testing integral parts of the system after each merge onto the main branch. These tests happen automatically after pull request. This ensures new code hasn’t broken old, working code.

The solution can evolve for future use. New functionality could be added in the future due to us commenting our code thoroughly and writing any documentation for complex functions.

# 7. Security Considerations
_What are the security implications of your solution? If your solution is large enough in scope to warrant its own threat model, please add it here, otherwise please describe how your solution impacts existing threat models._

There are a few security considerations in the application. 

First is the use of Cross Site Request Forgery (CSRF), this is used for all our forms to make them secure. This is done by using the flask-forms module.

We are also using flask-talisman to ensure the correct HTTP headers are enforced for every user that connects to the application, protecting us as the web server and the user.

# 8. Operational Readiness Considerations
_Discuss how your solution will support operational excellence, ensuring customer satisfaction with a frugal level of support._

_Aim to answer:_

_How your chosen solution will be deployed?_
_What metrics and alarms will be key to monitoring the health of your solution?_
_How are your solution limits enforced?_
_Will there be any throttling or blacklisting mechanisms in place?_
_Will there be any data recovery mechanisms in place?_
_If this is a multi-tenant solution, how are you dealing with noisy neighbour issues?_
_How will your solution be debugged when problems occur?_
_How will your solution recover in case of a brown-out?_
_Are there any operational tools required for your solution?_
_11. Risks and Open Issues_
_If there are any risks or unknowns, list them here. Are there any open questions which could impact your design for which you do not currently have answers? How are you going to get answers? Will any required team members be loaned to other teams during the time slated for implementation? Are all of required dependencies available in all the regions you need them? What are the one way doors, and are we sure we want to go through them?_

# 9. Solutions considered and discarded
_What alternatives have you have considered and discarded? Why don’t these work? Be brief, linking to other documents for details is ok, but always provide a summary inline._

_Only alternative solutions that an impartial observer would deem credible need be documented._

_If an alternative solution is not appropriate now, but may be in the future, please discuss potential migration paths._

(SHOULD WE HAVE THIS?)

# 10. Work Required
_Include a high level breakdown of the work required to implement your proposed solution, including t-shirt size estimates (S, M, XL) where appropriate. Also, specifically call out if this solution requires resources from other teams to be completed (away teams, dependencies etc.)_

The general work required for the system in order:
1. Creating the user side front end HTML/CSS/JavaScript.
1. Creating the database, so we can implement login system/upload GPX.
1. Implementing the login system (bring together front-end design + database).
1. Implementing the GPX file upload + mapping the GPX tracks.
1. Creating the manager front end HTML/CSS/JavaScript.
1. Making the manager view only accessible to manager.
1. Implementing the statistics and other information into the manager front end (database).