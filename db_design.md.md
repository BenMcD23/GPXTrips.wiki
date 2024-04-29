### Database Design Documentantion

# Initial Design

![UML Database Diagram](https://ucarecdn.com/f7716de7-7218-4418-841a-7e903f8ca979/Screenshot20240219at134255.png)

User (id [PK], email, first_name, last_name, password_hash, subscription_id [FK], date_created)
Subscription (id [PK], user_id [FK], plan_id [FK], date_start, date_end)
Plan (id [PK], name, monthly_cost)
Route (id [PK], user_id [FK], gpx_data)

Note: Passwords in the `password_hash` column are hashed using Werkzeug's hashing method. The following methods are utilized:
  - `set_password(password)`: Utilizes Werkzeug's `generate_password_hash` to securely hash and set the user's password.
  - `check_password(password)`: Utilizes Werkzeug's `check_password_hash` to verify if the provided password matches the stored hashed password.

![Method Interface](https://ucarecdn.com/3f929feb-3308-4e76-b330-20efdf88f18d/Screenshot20240219at134850.png)

# Database considerations and developments during the progression of the project

## Distinguishing active and inactive user accounts
During our group discussions, we realized the requirement of being able to distinguish between active and inactive user accounts. This distinction helps us in managing the user access and permissions for out database depending on whether they have a subscription or not. Rather than deleting the users account, we simply deactivate it after the duration of their subscription has ended.

## Adding metadata for routes - Route Name and Date
We recognized that having descriptive names for routes would help the user experience, since if we wanted to add multiple routes on our map and distinguish between them, we would add labels in the future. Additionally, capturing the upload time of each route allows users to track when routes were added or updated.

## Stripe Price ID for Plans
As we developed our understanding of the Stripe API, we realised we needed a way of integrating and linking the subscriptions associated with the Stripe Dashboard to our own API, so we added a stripe_price_id which we populated along with the weekly, monthly, and yearly plans in the database - making it possible for Stripe Webhooks to be used to inform us about any user interactions with the subscriptions.

## Subscription Customer ID and Active Status
Integrating with subscription management services like Stripe required additional attributes to track subscription-related information. By including the customer_id attribute in the Subscription class, we established a link between subscriptions in our system and their corresponding customer profiles on Stripe, similar to how we did in the Plan model.

> Add motivations for SubscriptionStats, Friendship, FriendRequest rather than using database queries to find stats, etc.

# Additional Tables added

## SubscriptionStats
As our application evolved, we decided to create a separate table for historical analysis of the subscriptions rather than relying solely on ad-hoc queries. This choice was decided by the team after considering the need for scalability - since as subscriptions grow, it becomes more computationally expensive to perform multiple complex queries on the subscriptions table. Additionally, data retrieval becomes easier as we can create helper functions such as `add_to_stats(subCost)` or `get_current_buisness_week()` to modularise the code better, as well as create an association with the other tables indirectly.

## Friendship

## FriendRequest

# Final database design
![UML Database Diagram](https://ucarecdn.com/b671b678-bfc1-4235-a589-dd1c323a30a8/New_Database_Design.png)


*Footnote: There is a possibility of adding a future entity, such as a `Purchases` table, to handle additional functionality related to user purchases.*
