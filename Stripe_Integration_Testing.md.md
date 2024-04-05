# Stripe Integration Testing

Stripe's API already includes all neccessary payment form validation and card verification, as well as handling the transfer of money. However, it is necessary to test our application's integration with the Stripe API.
It is not possible to automatically test the stripe integration due to the requirement of running a local server to handle webhook requests.
Therefore, we manually test our Stripe integration here.

Tools:
- Stripe dashboard
- Stripe CLI
- Flask debug environment

Test Plan:
1. Subscribe button takes user to checkout
2. Back button cancels checkout
3. Completing checkout incorrectly prevents subscription from being started
4. Completing checkout correctly creates subscription in Stripe
5. Stripe sends subscription information to application webhook
6. Application webhook creates subscription
7. Cancel subscription button cancels subscription in Stripe
8. Cancel subscription button removes active subscription in application

### 1. Subscribe button takes user to checkout

Upon clicking subscribe button, user is taken to corresponding checkout screen. Returns OK
"GET /checkout?plan_duration=1_year HTTP/1.1" 200 -

### 2. Back button cancels checkout

Upon clicking back button on checkout screen, the user is taken back to plan selection screen.

### 3. Completing checkout incorrectly prevents subscription from being started

Filling out fields incorrectly, or leaving required fields empty, stops the user from proceeding due to Stripe's validation and verification.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124249734/2cd45777-9771-47f8-a71f-a23a869c5f19)

### 4. Completing checkout correctly creates subscription in Stripe

Upon filling out the form correctly, the user is redirected to the map screen. In the Stripe dashboard, the subscription can be seen.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124249734/e8a41425-db2c-48b7-b17e-2352867145e1)

### 5. Stripe sends subscription information to application webhook

As seen in the Stripe CLI, subscription information is sent to the webhook correctly.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124249734/d9a8857e-218d-43ff-bc21-b5b1d0ae1a82)

### 6. Application webhook creates subscription

Subscription is created in application database.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124249734/7ca6cef1-85ba-40ad-8e48-36af4daf5a3e)

### 7. Cancel subscription button cancels subscription in Stripe

Cancelling the subscription in the user profile page removes it from Stripe.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124249734/96422701-d8db-40bf-85dc-2020c3046021)

### 8. Cancel subscription button removes active subscription in application

Subscription becomes inactive in application database.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124249734/79346600-5dbd-4514-b3e9-c5384e3ed22e)