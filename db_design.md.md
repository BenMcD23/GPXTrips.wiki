### Database Design Documentantion
![UML Database Diagram](https://ucarecdn.com/f7716de7-7218-4418-841a-7e903f8ca979/Screenshot20240219at134255.png)

User (id [PK], email, first_name, last_name, password_hash, subscription_id [FK], date_created)
Subscription (id [PK], user_id [FK], plan_id [FK], date_start, date_end)
Plan (id [PK], name, monthly_cost)
Route (id [PK], user_id [FK], gpx_data)

Note: Passwords in the `password_hash` column are hashed using Werkzeug's hashing method. The following methods are utilized:
  - `set_password(password)`: Utilizes Werkzeug's `generate_password_hash` to securely hash and set the user's password.
  - `check_password(password)`: Utilizes Werkzeug's `check_password_hash` to verify if the provided password matches the stored hashed password.

![Method Interface](https://ucarecdn.com/3f929feb-3308-4e76-b330-20efdf88f18d/Screenshot20240219at134850.png)


*Footnote: There is a possibility of adding a future entity, such as a `Purchases` table, to handle additional functionality related to user purchases.*
