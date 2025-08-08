Good pull request review ensures code quality, maintains project consistency, fosters collaboration among team members, and reduces vulnerability by allowing developers to identify and address potential security flaws before they are merged into the codebase.

## PR Creation

A good pull request begin at its creation. We shall follow the trinity of PR creation as outlined by [GitHub docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/best-practices-for-pull-requests#best-practices-for-creating-pull-requests). Here is a recap. 

1. Write small PRs: Aim to create small, focused pull requests that fulfill a single purpose. Smaller pull requests are easier and faster to review and merge, leave less room to introduce bugs, and provide a clearer history of changes. In cases where a small PR isn't possible, well-written review guidance as described in step 3 should be followed.
2. Review your own pull request first: Review, build, and test your own pull request before submitting it. This will allow you to catch errors or typos that you may have missed, before others start reviewing.
3. Provide context and guidance: Write clear titles and descriptions for your pull requests so that reviewers can quickly understand what the pull request does. In the pull request body, include:
    - the purpose of the pull request
    - an overview of what changed
    - links to any additional context such as tracking issues or previous conversations

    To help reviewers, share the type of feedback you need. For example, do you need a quick look or a deeper critique?
If your pull request consists of changes to multiple files, provide guidance to reviewers about the order in which to review the files. Recommend where to start and how to proceed with the review.

## PR Review
Reviewing a PR can be time-consuming, and each PR is different, potentially requiring reviewers to pay attention to specific areas. In general, use these guidelines to aid your reviews:

1. Focus on Code Quality: Prioritize reviewing the code for readability, maintainability, and adherence to best practices.
2. Security Review: Pay special attention to potential security vulnerabilities and ensure that proper security measures are implemented.
3. Provide Constructive Feedback: Offer specific, actionable feedback to the author to help them improve their code and skills.
4. Communicate Effectively: Foster open communication and collaboration between reviewers and authors to address any concerns or questions.
5. Test Cases: Verify that the code changes include relevant test cases to cover new functionality and edge cases.

## PR Merge
The number of approvals required from reviewers depends on the size of the team. In the case of Team Evergreen, **2** approvals are needed by default. However, in cases where this isn't possible, such as when developer(s) are on vacation, 1 approval might be sufficient, but it is recommended to invite developers from another team to conduct a review.

## PR Test and QA review strategy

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