# Users
* Will need roles for HR admin and Departmental representative **(DR)**
* DRs will only be able to initiate and view status of forms initiated by their dept.  Will need means of tying dept to user account.
* Give option of receiving email notifications?
### 
* Do we need separate roles for access to Faculty vs Volunteer vs Etc?

# Step 1: Initiate consent process
* DRs will create a Candidate record, completing the equivalent of [Notification and Authorization for Release of Information for Criminal Background Check](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwilod7B4v_UAhVDSyYKHVchDwwQFggmMAA&url=https%3A%2F%2Fmedicine.uiowa.edu%2Ffacultyaffairs%2Ffacultyaffairs%2Fsites%2Fmedicine.uiowa.edu.facultyaffairs%2Ffiles%2Fwysiwyg_uploads%2FBackground%2520Check%2520Consent%2520Form%25202013%2520%25283%2529.pdf&usg=AFQjCNHCBXv_zZiQZuuZD9_4gcwrxZQ_0Q&cad=rja) plus the top part of _Notification and Authorization for Release of Information for Criminal Background Check_.
* Candidate email will be generated with unique link (GUID) included.
* HR admin(s) to be notified by email of new Candidate entries(?)
### 
* Allow means to designate a candidate type of Faculty, Volunteer, Temp Worker, etc.
* They will likely be revising the current forms to eliminate and/or generalize text.  Some fields might be removed.
* Add "Anticipated start date" and "Req. #" (is that requisition?) to fields on first page of _External Background Investigation Consent Form_
* Need means of cancelling process.  (And ability to provide reason?)

# Step 2: Candidate forms
* Candidates will follow link from email to access their personal page of site.
* Ability to save/retain data will not be provided.  Forms must be completed in "one shot".
* Candidate will be given n days from time email was sent to complete form
* Need means of adding signature when submitting.  Will probably want to store a checksum value.
* DRs and HR admin(s) to be notified by email of submission(?)
* Is separate signature needed for both forms, or can we use one to cover both

## Step 2a: Disclosure form
* May want to link to _Summary of Your Rights_, etc, rather than including text on forms.

## Step 2b: Candidate consent form
* SSN/Driver license/etc to be stored in the vault

# Step 3: Finalize
* HR admin will review submission and initiate background check.
* Once background check completed, HR admin will complete equivalent of _FOR INTERNAL USE ONLY_ section at bottom of _Notification and Authorization for Release of Information for Criminal Background Check_.
* DRs to be notified by email of processing completion

# Review
* Need view that lists applicants and status of processing.
* DRs will have access to this view, but only for their dept.

# Reports
* Report that dumps everything into Excel as a sort of backup

# Other
* Log status changes