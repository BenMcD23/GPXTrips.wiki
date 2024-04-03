# Stripe Integration Testing

Stripe's API already includes all neccessary payment form validation and card verification, as well as handling the transfer of money. However, it is necessary to test our application's integration with the Stripe API.
It is not possible to automatically test the stripe integration due to the requirement of running a local server to handle webhook requests.
Therefore, we manually test our Stripe integration here.

Tools:
- Stripe dashboard
- Stripe CLI

Test Plan:
1. Subscribe button takes user to checkout
2. Completing checkout incorrectly has no effect
3. Completing checkout correctly creates subscription in Stripe
4. Stripe sends subscription information to application webhook
5. Application webhook creates subscription
6. Cancel subscription button cancels subscription in Stripe
7. Cancel subscription button removes active subscription in application
