# 1. Introduction
## Objectives of testing
The primary objective of testing application systems is to: assure that the system meets the full requirements, including non-functional requirements, and fit metrics for each quality requirement, and satisfies the use case scenarios, and maintain the quality of the product.  At the end of the project development cycle, the user should find that the project has met or exceeded all of their expectations as detailed in the requirements.  
Any changes, additions, or deletions to the requirements document, Functional Specification, or Design Specification will be documented and tested at the highest level of quality allowed within the remaining time of the project and within the ability of the test team.

The secondary objective of testing application systems will be to: identify and expose all issues and associated risks, communicate all known issues to the team, and ensure that all issues are addressed in an appropriate matter before release.  As an objective, this requires careful and methodical testing of the application to first ensure all areas of the system are scrutinized and, consequently, all issues (bugs) found are dealt with appropriately.

# 2 Scope of testing
## In Scope
* Login system validation - Testing only valid information can be entered into the system. Testing that a user can register and login successfully.
* GPX file upload validation - Testing that only GPX files can be uploaded, if they aren’t in the correct format, they can’t be uploaded. Check the structure of the file to make sure it is valid.
* GPX track mapping - This needs to be tested manually, seeing if the track is added to the map.
* UI responsiveness - This will be tested manually using Google Chromes dev tools to resize the screen for different devices.
* UI accessibility - Tested manually using the Google Chrome extension WAVE tool (https://chromewebstore.google.com/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh).
* Manager view - Testing if correct data is displayed (e.g. revenue estimates)
* Friends System - Testing is a user can send a friend request to another user, and if the user that the request was sent to can accept or reject the request.

## Out of Scope
* Database validation - No invalid data should be entered into the database, all validation is done before data is entered into the database.
* Payment form - Used a reliable API for it which is already tested.

# 3. Test Strategy
Our main strategy to testing is to use Test Driven Development (TDD). Wherever we can we are going to write tests first, and then see if our solution passes those tests. This validates the correctness of our code. Additionally this encourages incremental development.

With each pull request being made to main this integrates the Continuous Integration. The code is going to be automatically tested through regression, to make sure that newly added code has not broken the existing functionality.

Not all of the solutions requirements can be auto tested, such as the responsiveness of the website. Here we will test manually.

# 4. Types of Testing conducted
* Unit tests - Check each function/module to see if they work properly. Done with PyTest
* Regression testing - After each pull request to the main branch, all the unit tests are going to be automatically ran again to ensure new code does not interrupt the old functionality. Done via Github Actions.
* Accessibility testing - Make sure the website can run and is usable on mobile devices and different browsers, for users without and with disabilities (e.g. visual impairment). 
* Black box testing - For the Stripe API
* Acceptance Testing - Ensures the end-user can achieve the goals set in the backlog, determining if the software is acceptable for delivery or not.

# 5. Control Procedures
## 5.1 Reviews
At each end of sprint meeting we will do a review of the code we have produced within the sprint, where we will validate the requirements we set for the sprint from the backlog match what the code does.
 
## 5.2 Bug Review Meetings
Bugs will be discussed in all of our meetings if they are to arise. This will ensure they are addressed and solved as soon as possible in order to prevent the project from being slowed down.

# 6. Risks and Issues
| Risk/Issue | Type | Mitigation |
| ---------- | ---------- | ---------- |
| A slip in the schedule | Schedule | Could result in subsequent slip in testing, therefore undone issues will be carried over to the next sprint |
| PyTest compatibility with flask | Technical | We will assign a team member to research how the testing works and get them to inform and train the other team members on how to use the testing framework |
| Unit tested cannot be used for everything | Technical | At each meeting where code has been merged, we will manually test the parts of the application which were updated |
| Github Actions | Technical | Assign a team member to research how to set up Github Actions in our project and whether it is compatible with Flask and PyTest |
| No communication within the team | Management | Make sure to have regular meetings. Additionally have an active Teams group chat for any pressing matters/issues |
| No proper planning of resources | Management | Plan each sprint and split the work evenly between the group members. |
| Failure to address priority disputes. | Personnel | Voting done between group members if there is a disagreement. |
| Requirements that are not clear | Requirements | Ask the stakeholder for elaboration on the requirement if necessary

# 7. Test Logistics
## 7.1 Who will test?
* Everyone will test while programming their respective parts.
* Tests will also be ran automatically at each pull request to main.
* Tests which need to be done manually will be done by the respective development part team member (e.g. UI testing done by Joe and Fidele).

## 7.2 Team members:
Reminder of development pairs:
| Development Part | People |
| -- | -- |
| Application | Ben and Jakub (Additionally James and Hansel after Sprint 1) |
| UI design | Joe and Fidele |
| Database | James and Hansel |

|   | Member | Tasks | Who? |
| - | ------ | ----- | ---- |
| 1 | Test Manager | Manage the whole project.<br>Define project directions. | James (Lead Dev) |
| 2 | Tester | Identifying and describing appropriate test techniques/tools/automation architecture.<br>Verify and assess the Test Approach. | Jakub (+ respective development areas for manual tests) |
| 3 | Developer in Test | Write unit tests. | All (Write tests for own code) |

## 7.3 When will we test
* The unit tests ran automatically whenever changes are made to the main branch.
* The manual tests will be done at our meetings, where large amounts of code are merged onto main. Any issues from merged code can then be debugged with all members of the team or assigned to a specific member.

# 8. Test Criteria
## Suspension Criteria
* We decided as a team if any of the unit tests fail, we should refrain from merging code that involves the unit being tested until the problem has been fixed.
* This is due to the tight standards of the project, each and every part is integral to the full solution, so if one unit does not work we can still carry on working on the other ones.
* Although, we did decide that if for any reason some of the UI is not responsive, we can still continue development ignoring the issue, while the UI team fixes it.

## Exit Criteria
* Run rate must be 100% unless a clear reason is given.
* Pass rate must be 100% unless a clear reason is given.
* Most of the UI must be responsive and accessible.

## System:
|   | Resource | Used for? |
| - | ------ | ----- |
| 1 | GitHub Actions (Uses Ubuntu) | Auto runs unit tests at each pull request to main. Regression testing, ensuring new code does not break the old, working code. |
| 2 | Personal Computers | Manual testing, such as UI responsiveness. |
| 3 | University Computers | Making sure the project works on University machines |