# 1. Description of the Problem

## Stakeholder 1 - User
We need the design a system where end users can create an account and login. They then need to purchase a subscription to use the services.

The user can then upload GPX track files, which are then saved to their account. The user can then map these GPX tracks on a map and download these files if required.

The user can also add other users as friends and then map their friends uploaded GPX tracks.

## Stakeholder 2 - Manager/Owner
The manager account must be able to access their own separate manager page(s). 

One page is where the manager can display info about revenue, this includes past revenue and future estimated revenue.

There is also another page, where the manager can see all users accounts and perform actions, such as deactivation, on the accounts.

# 2. Solution Requirements
## Stakeholder 1 - User
We need to create a web application, this application allows users to register an account. The users can then login and purchase a plan to use the website.

While the user hasn’t purchased a plan, the purchase plan page is the only page the user will be able to access other than the login and register page.

After the user has purchased a plan, they can upload GPX track files and map them on the map. They can display multiple tracks on the page at the same time, including their friends’ tracks.

Friends will be added through a separate friend management page, with them being able to add and remove friends.

On a user profile management page, the user can change/cancel their subscription and change their password and email.



## Stakeholder 2 - Manager/Owner
This section can only be accessed by 1 individual account initially, this account can then make other accounts manager accounts through the user management page.

There will be a page where the manager can display statistics such as the revenue between the managers selected dates and the future estimated revenue.

On another page, the manager will be able to access individual accounts and perform actions on the accounts, such as delete the account or give the account manager access.

## General
Another requirement is security. Security needs to be ensured for the user’s protection and our protection as a paid product.

# 3. Out of Scope (Non-goals)

The out-of-scope items are extra functionality that was not defined in the backlog.

The out-of-scope items that we will add if time allows will be:
1. User can change their details such as password and email.
1. The manager can change the pricing from the manager view.

# 4. Solution
## Component Diagram
![UML Component Diagram](https://ucarecdn.com/e9c7c315-fcea-4dda-abfb-c49839470066/-/preview/764x566/)

This is an abstracted component diagram, there are a few templates/views missing, but these function in similar ways to the ones displayed.
## Implementation Diagram
![UML Implementation Diagram](https://ucarecdn.com/722c55e6-4e91-4922-9e05-12c903f908d2/-/preview/1000x245/)

The manager view is displayed by logging in with the manager login.

The solution is a web-based solution. We are using flask to build the web application, with a SQL-alchemy database.

We aren’t sure about the scalability of the application. The database will most likely be the main bottleneck to scale the system. We believe that the system will be able to handle at least a few thousand users, but in the future, we may have to consider migrating the database to a more efficient system if our user base grows.

Now there are some limits to the solution. Such as the user friending system doesn’t allow the user being friended to accept or deny it. So, when a user adds another user, they can see all their uploaded tracks, with no restriction.

To ensure quick recovery after faults, we are unit testing integral parts of the system after each merge onto the main branch. These tests happen automatically after pull request. This ensures new code hasn’t broken old, working code.

The solution can evolve for future use. New functionality could be added in the future due to us commenting our code thoroughly and writing any documentation for complex functions.

# 5. Security Considerations

There are a few security considerations in the application. 

First is the use of Cross Site Request Forgery (CSRF), this is used for all our forms to make them secure. This is done by using the flask-forms module.

We are also using flask-talisman to ensure the correct HTTP headers are enforced for every user that connects to the application, protecting us as the web server and the user.

# 6. Solutions considered and discarded

We considered building our UI using React but the majority of our team members have not worked with React before. We decided to use just pure HTML and CSS due to our familiarity with these languages.

A possible future solution would be to build an app for mobile devices.

# 7. Work Required

The general work required for the system in order:
1. Creating the user side front end HTML/CSS/JavaScript.
1. Creating the database, so we can implement login system/upload GPX.
1. Implementing the login system (bring together front-end design + database).
1. Implementing the GPX file upload + mapping the GPX tracks.
1. Implementing GPX file download.
1. Creating the manager front end HTML/CSS/JavaScript.
1. Making the manager view only accessible to manager.
1. Implementing the statistics and other information into the manager front end (database).
