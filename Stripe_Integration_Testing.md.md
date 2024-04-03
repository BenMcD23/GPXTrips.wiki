# Stripe Integration Testing

Stripe's API already includes all neccessary payment form validation and card verification, as well as handling the transfer of money. However, it is necessary to test our application's integration with the Stripe API.
It is not possible to automatically test the stripe integration due to the requirement of running a local server to handle webhook requests.
Therefore, we manually test our Stripe integration here.