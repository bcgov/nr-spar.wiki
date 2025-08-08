This documentation includes the testing strategy for each single feature ticket as well as the PROD release. 

Test process for single ticket: 
Ticket status: Work in Progress

When developers are working on a ticket, developers should take the responsibility of that ticket, which includes:

Understand the requirement in the ticket, discuss with team members if there is any concern or question about the implementation, design, UI etc.
If this is an api change, add or update the unit tests in code
If this is a frontend change and the component is stable that we won't modify it in the near future, write an integration test. In the case there is no need to write a test at this moment, we still need to think and keep in mind what we need to test, and do it manually
Run the application locally and test the changes
Do function test for the changes related to the ticket, both success and error cases
Make sure it meets the acceptance criteria
Make sure it aligns with the design
If in any case we feel the scope of the ticket increases, could always create a follow up ticket to address. Link the current and new tickets, also need to put a comment to explain the situation. We can do the adjustment based on the situation for the current ticket, but the changes need to be good enough to go to production, and won't confuse our users
Do regression test for the rest of the application, make sure the current change won't impact the existing functionality
Create a pull request for review, and describe what has been done in the pull request description
Check SonarCloud analysis to see if there is any security warnings or code smells
Check pipeline running for PR opening
Notify a designer on the team to review the PR if the code affects something user-facing.
Once PR is approved, merge the PR and check the pipeline running for TEST deployment
Test in dev environment
Do function test for the changes related to the ticket, both success and error cases
Do regression test for the rest of the application, make sure the current change won't impact the existing functionality
Ticket status: Review

Follow the PR guideline here: https://github.com/bcgov/nr-spar/wiki/Pull-Request-Guideline

Review process for PROD release: 

When the team is ready to publish a release in PROD environment, we need have at least one developer and one non-technical team member (normally PO) to test in SPAR TEST environment.

Do user test and functional test to confirm all the new features and fixes added since last release meet the business requirement (our new features since last release can be found in the release please pull request)
Do regression test to make sure the rest of application still works as expected
Do stress test and try to break it, to see if there is any missing bugs or improvement we need to capture

Once we are done for the prod release, we need at least one developer and one non-technical team member (normally PO) to verify the SPAR PROD environment. 


   


