This is how it should work -
 
1. Get the Name, Email, Phone and PIN Code.
2. Validate everything for syntax. 
3. Verify email with URL
4. Verify phone number with SMS and a code.
5. Continue without verification, not a blocker.
6. Nag popups asking for verification.
7. Next login, reminder to verify and resend the email/sms.

## Types of Users

### Volunteer
1. Needs verification
2. Can volunteer for schools
3. Store information of what/where/when they have volunteered for
4. Whether they have been sent a pre-event and post-event email.
5. Whether they have submitted a SYS? (Too hard?)

### Donor
1. Needs verification
2. Can donate to schools
3. Store information of what/where/when they have donated
4. Confirm whether they have donated?
5. Whether they have submitted a SYS? (Too hard?)

### Organization Manager
1. Is associated with an organization
2. Can manage volunteer / donation requests for that organization

### Developer
1. Gets API Key to use API
2. Can track API usage
3. Question: Does this need its own model?

### Internal Staff / Superuser
1. Has 'superuser' privilleges to do whatever they want.
2. Can probably be managed using django is_superuser flag, etc.