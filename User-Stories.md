## Logging In & Viewing Emails

**User Story:** As a user, I want to login and access my emails.

**Substories:**
- As a user, I want to securely login to the email client.
- As a user, I want to be able to access and view my emails.

**Task Breakdown:**
- Create an interface with which to register an account.
  - Create a page for registering an account.
  - Create an input box to capture email address.
  - Create an input box to capture email password.
  - Create an input box to capture IMAP server.
  - Create an input box to capture SMTP server.
  - Create an input box to capture SMTP port number.
  - Create a selection box to capture encryption type (ssl or tls).
  - Create a button for submitting the data captured in the registration form.
  - On submission, store the user's data locally in a database.
- Create an interface with which to login to the email client.
  - Create a page for registering an account.
  - Create an input box to capture email address.
  - Create an input box to capture email password.
  - Create a button for submitting the data captured in the registration form.
  - On submission, verify that the email/password pair matches one in the database. 
    - If so, login the user. 
    - If not, display message that the email/password pair is incorrect.
- Create an interface that allows a user to view their emails.
  - Create a page for viewing emails.
  - If and only if a user is logged in, allow access to a page to view their emails.
  - Create a button that allows syncing of emails from email server with the client.
    - On submission, sync emails.

**Acceptance Test:** 
- Launch the email client.
- Go to the registration page.
- Input registration info.
- Submit registration info.
- Go to the login page. 
- Input email/password pair that was registered on previous page.
- Submit input for login; confirm login successful.
- Select "sync mail" button.
- Confirm emails have populated the page

**Story Points:** 5

**Risk & Uncertainty:** Moderate

**Priority:** High

## Compose, Edit, & Send Emails

**User Story:** As a user, I want to compose, edit, & send emails.

**Substories:**
- As a user, I want to neatly compose messages.
- As a user, I want to edit composed messages.
- As a user, I want to send emails to others.

**Task Breakdown:** 
- Create an interface that will be used to Compose, Edit, & Send Emails.
  - Create a "To" submission area to allow users to specify the receiver of the email.
  - Create a "Subject" submission area to allow users to present a topic for emails.
  - Create a "Content" submission area to allow users to compose emails.
  - Integrate the "Summernote" text editor to allow users to edit the body of emails.
  - Create a "Send" button so that users can finalize and send their emails.

**Acceptance Test:**
- Launch email client
- Go to "Compose Message" in the navbar
- Input "To" information
- Input "Subjet" information
- Input "Content" information
- Edit content using "Summernote" text editor
- Use the "Send" button to finalize and send the email.
- Confirm that the Email has been sent.

**Story Points:** 4

**Risk & Uncertainty:** Low

**Priority:** High

## Search & Forward Emails

**User Story:** As a user, I want to search and forward emails.

**Substories:**
- As a user, I want to use varying search criteria to view specific emails.
- As a user, I want to forward emails to other users.

**Task Breakdown:** 
- Create an interface to search for emails
  - create a search button
  - create a text box to enter search criteria
  - create forward button
  
**Acceptance Test:**
- Launch the email client
- Go to the login page
- Input email/password pair that has been previously registered (if not registered, register account)
- Submit input for login
- Navigate to page to search email
- Search for email in search box
- Select email to forward
- Forward the email
- Confirm that email has been forwarded

Story Points: 3

Risk & Uncertainty: Low

Priority: Moderate

## Send Attachments

**User Story:** As a user, I want the ability to send attachments.

**Substories:**
- As a user, I want to send various file types.

**Task Breakdown:**
- On the page for sending emails, create an interface for sending attachments.
  - Create a button for launching a file explorer.
  - Create a file explorer that allows the user to select a file they want to attach.
  - Create two buttons on the file explorer: 
    1. To confirm the file they want to attach.
    2. To exit the file explorer.
- If a file has been selected through the file explorer, attach the file to the email to be sent.

**Acceptance Test:** 
- Launch the email client.
- Go to the login page. 
- Input email/password pair that has been previously registered (if not registered, register account).
- Submit input for login.
- Navigate to page to create a new email.
- Complete the new email form input.
- Open the attachment file explorer and select a file to attach.
- Send the email with the attached file; confirm email was sent with attachment.

**Story Points:** 1

**Risk & Uncertainty:** Low

**Priority:** Low