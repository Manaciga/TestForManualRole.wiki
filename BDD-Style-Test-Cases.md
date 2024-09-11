
@Login
Feature: Valid User Login
Scenario: Log into Gmail account
Given the user is on Gmail home page
When the user enters valid Gmail credentials
Then the user should log into  their mail account successfully

@compose
Feature: Compose email
Scenario: Verifying compose email option
Given the user logs into their Gmail account
When the user on compose mail page and enters "Subject" and "Body"
And the user enters valid email address in "To" field
Then the mail should be sent successfully
Subject  |Boody
Incubyte |QA Test for incubyte