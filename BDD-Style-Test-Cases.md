
@Login
Feature: Valid User Login
Scenario: Log into Gmail account
Given the user is on Gmail home page
When the user enters valid Gmail credentials
Then the user should log into  their mail account successfully

@compose
Feature: Compose mail
Scenario: Verifying compose email option
Given the user logs into their Gmail account
When the user lands on inbox page and clicks the Compose button
And the user enters valid email address in "To" field
Then the user redirected to compose mail page

@send
Feature: Send email
Scenario: Verifying send email option
Given the user logs into their Gmail account
When the user on compose mail page and enters "Subject" and "Body"
And the user enters valid email address in "To" field
Then the mail should be sent successfully
Subject  |Boody
Incubyte |QA Test for incubyte

@multiplerecipients
Feature: CC and BCC
Scenario: Sending mail with CC and BCC
