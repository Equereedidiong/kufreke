# Kufreke Handwritten Fix Log After Debate


This is a record of all the top fixes that was the by product of the debate I ran between the following perosnalities:

1.  Ade: Product Manager
2. John Brendan: Skeptical Engineer 
3. Uchenna: Hospital doctor
4. Shukura: AI Trust reviewer

#THE ACCEPTED FIXES

1. Non-destructive re-uploads: If  adepartment re-schedules Uchenna for a shift it might distort the previosuly written schedule that was mapped on google calendar. 

The Fix: We can state upfront that re-uploading the same schedule but revised does not automatically change the
previosuly mapped schedule on google calendar

Why it matters: Updated shifts can become confusing there should be a work around so that every user experience good ux when using the product and Kufreke does unknowingly fill up duplicates irregular schedule on users calendar.
 
Reason: This is so that we can avopid scope creep as highlighted by the Skeptical Engineer John Brendan. 


2. Date Ambiguity: OCR produces a date reading that is incomplete e.g 03/04 without a year.

Why it matters: OCR should extract accurate dates data so that scheduling on google calendar can be seamless for the user not complicated. 

The Fix: Default to the current year.

Reason: Schedules are typically for the current year but a proof check would also be made before it its mapped to google calendar. 

3. Context-Aware Name Matching: A user name could be Dr. A. Adeyemi but on the document it could be Dr. Adeyemi
OCR could extract and turn a character off. 

Why it matters: Context is required for OCR especllay if two people have the same name and this might conflict with each other. 

Reason: This can mean that Kufreke maps the wrong persons schedule to another one unknowingly and this would distort the accuracy of the application. 

#REJECTED FIXES

1. Pre-Launch Policy Sign-Offs: 

Why Rejected: This would imply project screep and we need to make sure the app is functional firts and then we worry about policy post launch saince we are dealing with a controlled set of users at launch. 

#ASSUMPTIONS

1. Launching to an uncontrolled user set: The policy decsiions was from theassumption that we are going to market as soon as we have a working MVP in out hands write out the bat. 
