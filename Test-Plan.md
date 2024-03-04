# 1. Test Strategy
Our main strategy to testing is to use Test Driven Development (TDD). Wherever we can we are going to write tests first, and then see if our solution passes those tests.

Each a pull request is made to main, the code is going to be automatically regression tested, to make sure that new code hasn’t broken old code.

Not all of the solutions requirements can be auto tested, such as the responsiveness of the website. Here we will test manually.

# 2. Scope of testing
## In Scope
* Login system validation - Testing only valid login information can be entered into the system. Testing that a user can login.
* GPX file upload validation - Testing that only valid GPX files can be uploaded, if they aren’t in the correct format, they can’t be uploaded.
* GPX track mapping - This needs to be tested manually, seeing if the track is added to the map.
* Friend adding system - Test that users can add other users as friends via email address.
* UI responsiveness - This will be tested manually using Google Chromes dev tools to resize the screen.
* UI accessibility - Tested manually using the Google Chrome extension WAVE tool (https://chromewebstore.google.com/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh).
* (ADD API TESTING POSSIBLY) (STRIPE)
* (OWNER TESTING)

## Out of Scope
* Database validation - No invalid data should be entered into the database, all validation is done before data is entered into the database.
* (MAYBE SECURITY?)

# 3. Testing Types
* Unit tests - We are going to write unit tests wherever we can. 
* Regression testing - After each pull request to the main branch, all the unit tests are going to be automatically ran again to ensure new code doesn’t break old code.
* (API TESTING)
* (Performance testing?????)

# 4. Risks and Issues
| Risk/Issue | Mitigation |
| ---------- | ---------- |
| We're not sure how PyTest works with flask | We will assign a team member to research how the testing works and get them to inform and train the other team members on how to use the testing framework|
| Not everything can be unit tested | At each meeting where code has been merged, we will manually test the parts of the application which need to be |
| (SOMETHING ABOUT TDD?) | |

# 5. Test Logistics
## Who will test?
* Most tests will be ran automatically at each pull request.
* Tests which need to be done manually will be done by the respective development part team member (e.g. UI testing done by Joe and Fidele).

Reminder of development pairs:
| Development Part | People |
| -- | -- |
| Application | Ben and Jakub |
| UI design | Joe and Fidele |
| Database | James and Hansel |

## When will we test
* The unit tests are ran at each pull request.
* The manual tests will be done at our meetings, where large amounts of code are merged onto main. Any issues from merged code can then be debugged with all members of the team.

# Test Criteria
## Suspension Criteria
* We decided as a team if any of the unit tests fail, we should refrain from merging code until the problem has been fixed.
* This is due to the tight standards of the project, each and every part is integral to the full solution, so they must all work.
* Although, we did decide that if for any reason some of the UI is not responsive, we can still continue development while the UI team fix those issues.

## Exit Criteria
* Run rate must be 100% unless a clear reason is given.
* Pass rate must be 100% unless a clear reason is given.
* Most of the UI must be responsive and accessible.

# Resource Plan
## Team members:
|   | Member | Tasks | Who? |
| - | ------ | ----- | ---- |
| 1 | Test Manager | Manage the whole project.<br>Define project directions. | James (Lead Dev) |
| 2 | Tester | Identifying and describing appropriate test techniques/tools/automation architecture.<br>Verify and assess the Test Approach. | Jakub (+ respective development areas for manual tests) |
| 3 | Developer in Test | Write unit tests. | All (Write tests for own code) |

## System:
|   | Resource | Used for? |
| - | ------ | ----- |
| 1 | GitHub Test | Auto runs unit tests at each pull request to main. Regression testing, ensuring new code doesn’t break old, working code. |
| 2 | Personal Computers | Manual testing, such as UI responsiveness. |