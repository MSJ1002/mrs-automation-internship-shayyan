1. Explanation
I built an automated workflow using n8n, Google Sheets, and Gmail
Problem: MRS gets many internship applications. Someone reads each one and replies by hand. This is slow, and bad email addresses are only found when the reply fails.
My solution:
1.	A person fills in a Google Form. The answer becomes a new row in a Google Sheet.
2.	n8n checks the Sheet every minute and finds each new row.
3.	It cleans the email (small letters, no spaces) and takes the first name.
4.	An IF node checks that the email is written correctly. Good emails get a confirmation email from Gmail.
5.	The workflow writes the result in the Status column: Confirmed, Invalid email or Email failed.
Flow diagram:
Sheets Trigger (Row Added)
        |
   Edit Fields (email, firstName)
        |
      IF (email matches regex?)
     /                         \
  true                        false
    |                           |
Gmail (send confirmation)    Update Row: Status = Invalid email
   /          \
success       error
  |             |
Update Row:   Update Row:

Implementation:
Google Sheets Trigger	        Finds each new application          	Trigger On: Row Added, every minute
Edit Fields	                  Makes clean email and firstName	      email = {{ $json.Email.toLowerCase().trim() }}, firstName = {{ $json['Full Name'].trim().split(' ')[0] }}, Include Other Input Fields ON
IF                          	Stops bad emails before Gmail fails 	{{ $json.email }} matches regex ^[^@\s]+@[^@\s]+\.[^@\s]+$
Gmail (Send a message)      	Sends the confirmation              	To {{ $json.email }}, subject uses {{ $json.firstName }}, n8n attribution OFF, On Error: Continue (using error output)
Update Row (Confirmed)	      Remembers that the email was sent	    Match column: [Email], Status = Confirmed
Update Row (Invalid email)   	Marks bad emails	                    Status = Invalid email
Update Row (Email failed)   	Marks Gmail errors	                  Status = Email failed

How to import and test:
1.	In n8n, open the three dots menu > Import from file, and choose workflow/T01-application-intake.json.
2.	Create your own Google Sheets and Gmail credentials and choose your own Sheet.
3.	Add the column Status to the Sheet, and add test rows (use fake data and your own email address).
4.	Click Execute workflow, then Publish and add a new form answer

Confirmed     Email failed

