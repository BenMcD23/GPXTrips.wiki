# 1. Test Strategy
Our main strategy to testing is to use Test Driven Development (TDD). Where ever we can we are going to write tests first, and then see if our solution passes those tests.

Each a pull request is made to main, the code is going to be automatically regression tested, to make sure that new code hasnt broken old code.

Not all of the soltuions requirements can be auto tested, such as the responsiveness of the website. Here we will test manually.

# 2. Scope of testing
## In Scope
* Login system validation - Testing only valid login information can be entered into the system
* GPX file upload validation - Testing that only valid GPX files can be uploaded, if they arent in the correct format, they cant be uploaded.
* Friend adding system - Test that users can add other users as friends via email address.
* UI responsiveness - This will be tested manually using Google Chromes dev tools to resize the screen.
* UI accessability - Tested manually using the Google Chrome extensiton WAVE
(ADD API TESTING POSSIBLY) (STRIPE)
(OWNER TESTING)


