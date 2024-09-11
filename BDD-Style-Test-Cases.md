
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
Subject  |Body
Incubyte |QA Test for incubyte

@ccandbcc
Feature: CC and BCC
Scenario: Sending mail with CC and BCC
Given the user logs into their Gmail account
When the user on compose mail page and enters "Subject" and "Body"
And the user enters valid email address in "To", "CC" and "BCC" field
Then the mail should be sent successfully
Subject  |Body
Incubyte |QA Test for incubyte

@multiplerecepients
Feature: Mail for multiple recipients
Scenario: Sending mail to multiple recipients
Given the user logs into their Gmail account
When the user on compose mail page and enters "Subject" and "Body"
And the user enters valid email address in "To" field
Then the mail should be sent successfully
Subject  |Body
Incubyte |QA Test for incubyte

@attachment
Feature: MailAttachment
Scenario: Sending attachment with mail
Given the user logs into their Gmail account
When the user on compose mail page and enters "Subject" and "Body"
And the user enters valid email address in "To" field and attach a file
Then the mail should be sent successfully
Subject  |Body
Incubyte |QA Test for incubyte

@savedraft
Feature: Draft
Scenario: Mail getting saved under draft section
Given the user logs into their Gmail account
When the user on compose mail page and enters "Subject" and "Body"
And the user clicks save draft option
Then the mail should be saved under draft section

@sendolddraft
Feature: Send old drafted mail
Scenario: Sending the mail listed under drafts section
Given the user logs in to their Gmail account
When the user opens any mail listed under drafts section
And the user enter mail id in To field and clicks send button
The mail should be sent successfully

@schedulesend
Feature: Schedule the mail
Scenario: Scheduling the mail to send
Given the user logs into their Gmail account
When the user opens any mail listed under drafts section
And the user enter mail id in To field and click "Schedule sent" option
And the user selects future date and time 
Then the mail send should be scheduled successfully

@invalidmailid
Feature: Validatingemail
Scenario: Verifying error message for invalid mail id
Given the user logs in to their Gmail account
When the user is on compose mail page and enters "Subject" and "Body"
And the user enters invalid email address in To field
Then the error message should be displayed to enter valid mail id
Subject  |Body
Incubyte |QA Test for incubyte

@emptysubject
Feature: Mailwithoutsubject
Scenario: Verifying error message for without subject
Given the user logs in to their Gmail account
When the user is on compose mail page and enters no "Subject" and "Body"
And the user enters valid email address in To field
Then the error message should be displayed to add subject
Subject  |Body
-------- |QA Test for incubyte

@emptybody
Feature: Mailwithoutbody
Scenario: Verifying error message for without body
Given the user logs in to their Gmail account
When the user is on compose mail page and enters "Subject" and no "Body"
And the user enters valid email address in To field
Then the error message should be displayed to add subject
Subject  |Body
Incubyte |------------

@largeattachment
Feature: Mailwithlargeattachment
Scenario: Checking error message for large attachment
Given the user logs in to their Gmail account
When the user is on compose mail page and enters "Subject" and "Body"
And the user enters valid email address in To field and adds large size attachment and clicks send button
Then the error message should be displayed to add attachment with proper size
Subject  |Body
Incubyte |QA Test for incubyte

