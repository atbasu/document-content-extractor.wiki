# Correction Prompt

```
I am using the open AI completion api to to process the following prompt:
----------------------
Extract the values of the following fields from the closing confirmation text:
borrowerName_1: 1st borrower/signer name, not vendor/agent.
borrowerEmail_1: email of 1st borrower
borrowerCellPhone_1: cell number of 1st borrower
borrowerName_2: 2nd borrower/signer name, not vendor/agent.
borrowerEmail_2: email of 2nd borrower
borrowerCellPhone_2: cell number of 2nd borrower
Text:
Please remember

 Completion Reports must be submitted within 2 hours after appointment  (Click here to submit

Completion Report)

Confirmed
Pay

$ 75

Order From

Elite Signing, Inc

Order Contact

Name

Phone

Elite Signing Inc.

310-686-7756

After Hrs

310-686-7756

Email

dori@elitesigning.com

Client Contacts

Name

Email

Phone

Name

Email

Phone

Autumn Bender

Autumn.bender@portfolioescrow.com

949-270-0040

Erika Wilson

erika.wilson@portfolioescrow.com

949-270-0040 x2274

Order Details

Documents

Documents
Sent Via

EDOCS

Order
Number

File #

366

NB-10486-23

Signing Date

08/07/2023 12:00 pm

Signer(s)

Signer
Contact #

Property
Address

Signing
Address

Edward Brett Knight / Melanie C.
Knight
6199922024

8850 Weston Rd
Santee, CA 92071

8850 Weston Rd
Santee, CA 92071

Signing Type

Seller Only

Scanbacks

Required

Loan Officer

Name

Phone

Email

Special Instructions

Seller's will complete separate tax forms and wire instructions.

Our Client's Standard Instructions

1.  For a successful signing, please see below:

2.  Assigned Notary must contact Signer, within 1 hour of receiving the order, to

confirm/schedule signing appointment and address. This lets us know that you have accepted the

 
signing order.  Otherwise, the signing will be re-assigned.

3.  Signed docs must be dropped off at Fed Ex or UPS after signing appt for next day delivery.

 DO NOT wait for approval on scans, unless otherwise instructed to do so.

4.  For out-of-state (California) notaries: Please use the California Acknowledgement or Jurat provided
with the documents, as California recorder’s offices will NOT accept acknowledgements or jurats from
other states. Failure to complete the Acknowledgement or Jurat provided will delay the
transaction. Ensure notary stamp/seal is clear and legible. Do not stamp over wording or signatures. Ink
stamps only. Please do not change any verbiage in the notary sections. Please make certain
that your stamp and/or seal are not stamped or embossed over any typed verbiage. Your seal
must be VERY clear. Do not change the state of “California” where it states, “I certify under
Penalty of Perjury under the laws of the State of California that the foregoing paragraph is
true and correct”. If you have to make any corrections to anything you write in the notary
section, please make certain to line through it and place your initials. Please make certain to
print and sign your name exactly the way it appears in your Notary commission.
5.  Escrow Instructions - Important to READ throughly before proceeding to the signing appt.  
6.  Notary to use BLUE INK (not purple) unless otherwise instructed in Closing Instructions.
7.  Documents - CANNOT be signed before the date on the Deed of Trust/Mortgage.  Please verify once

you receive the documents.  If docs are dated after your scheduled appointment date, please let us know
immediately.

8.  Point of Contact - For questions on escrow documents or escrow related questions, Contact the Escrow
Officer(s) listed, but NOT questions on the loan documents.  Those questions need to be directed to the
Loan Officer.  Contact Elite Signing Inc. if you have concerns to who to contact.

9.  Trustee - Borrowers/Sellers should sign their name only and  DO NOT have them write any trustee

verbiage.

10.  Deed - Ensure notary stamp/seal is clear and legible.  Do not stamp over wording or signatures.  Ink

stamps only; Embossed stamps are not accepted. Please do not change any verbiage in the notary
sections.  Please make certain that your stamp and/or seal are not stamped or embossed
over any typed verbiage.  Your seal must be VERY clear.  Do not change the state of
“California” where it states, “I certify under Penalty of Perjury under the laws of the State of
California that the foregoing paragraph is true and correct”.  If you have to make any
corrections to anything you write in the notary section, please make certain to line through it
and place your initials. Please make certain to print and sign your name exactly the way it
appears in your Notary commission.

11.  Notice of Right to Cancel form (Refinance Loans) - If included in the package, be sure to correctly
fill in the form and have the borrower(s) initial next to the filled in dates. If dates are pre-populated,
please make sure the DATE of Transaction and Rescission Dates are correct.  If not correct, have the
borrower(s) cross out, correct, and initial.  If dates are missing, have the borrower add the missing dates,
and add their initials.

12.  Preliminary Change of Ownership Report (PCOR form) - If it is in the package, must be
completed by the Buyer!  Buyer needs to take a moment to read through the form and
complete ALL SECTIONS correctly. Their property taxes may be placed on the line by what
they do or do not complete.  Escrow does not have the authority to complete, and the form
will be rejected if not completed.

13.  Patriot Act Identification Form - Is to be completed by Notary if provided in pkg.  Some lenders

require 2 forms of identification.  Please check the form for instructions.

14.  Uniform Residential Loan Application - The top of page 1 must be signed regardless, if it is a joint

application or not.  At minimum, form also requires signature/date under section IX Acknowledgment &
Agreement and the Continuation Sheet page at the bottom.

15.  Important- Make sure the buyers/sellers sign and date wherever there is a  "Received, Read &

Approved" stamp.

16.  Print - Documents must be printed in correct letter/legal size.  Use

https://www.notaryrotary.com/mc/pdfsorter.asp to determine page size.  Print a second set to leave
with Signer(s).

17.  Please do not put a rubber band around documents.  Escrow needs to scan documents and they

need to be in good condition.

18.  NOTARY MUST WEAR MASK AND GLOVES. PLEASE DO NOT ACCEPT SIGNING IF YOU ANSWER
'YES' TO THE FOLLOWING: 1) Have you or household family members returned from international
travel within the last 14 days? 2) Have you or household family members had close contact with or cared
for someone diagnosed with COVID-19 within the last 14 days? 3) Have you or household family members
experienced any cold or flu-like symptoms in the last 14 days (fever, cough, sore throat, respiratory

illness, difficulty breathing)?

Our Payment Policy

Notaries are paid on the 15th and 30th of each month for invoices that have been paid by customer.


Do not change the name of the fields.
----------------------
However, the value of the following fields were extracted incorrectly:
borrowerName_1 : Autumn Bender
borrowerEmail_1 : autumn.bender@portfolioescrow.com
borrowerCellPhone_1 : 949-270-0040
borrowerName_2 : Erika Wilson
borrowerEmail_2 : erika.wilson@portfolioescrow.com
borrowerCellPhone_2 : 949-270-0040 x2274

it should be returning:
borrowerName_1 : Edward Brett Knight
This is the name of the signer, whereas Autumn Bender is the name of a client contact
borrowerEmail_1 : n/a
there's no signer email listed in the document,  autumn.bender@portfolioescrow.com is the email of the client contact
borrowerCellPhone_1 : 6199922024
This is listed as the signers contact #, whereas 949-270-0040 is the client contact number
borrowerName_2 : Melanie C.
KnightThis is the second name listed as the signer, whereas Erika Wilson is listed name of the client contact
borrowerEmail_2 : n/a
no email is listed for the signers, whereas erika.wilson@portfolioescrow.com
borrowerCellPhone_2 : 6199922024
This is the only signer contact # listed, whereas  949-270-0040 x2274 is the client contact number

How can the definition of the wrongly extracted fields be corrected in the prompt to extract the right values?
```

# Response

To correct the definition of the wrongly extracted fields in the prompt, you can make the following adjustments:

```plaintext
Extract the values of the following fields from the closing confirmation text:
borrowerName_1: 1st signer's full name (not client contact).
borrowerEmail_1: email of 1st signer (if available).
borrowerCellPhone_1: cell number of 1st signer.
borrowerName_2: 2nd signer's full name (not client contact).
borrowerEmail_2: email of 2nd signer (if available).
borrowerCellPhone_2: cell number of 2nd signer.
Text:
Please remember

 Completion Reports must be submitted within 2 hours after appointment  (Click here to submit

Completion Report)

Confirmed
Pay

$ 75

Order From

Elite Signing, Inc

Order Contact

Name

Phone

Elite Signing Inc.

310-686-7756

After Hrs

310-686-7756

Email

dori@elitesigning.com

Client Contacts

Name

Email

Phone

Name

Email

Phone

Autumn Bender

Autumn.bender@portfolioescrow.com

949-270-0040

Erika Wilson

erika.wilson@portfolioescrow.com

949-270-0040 x2274

Order Details

Documents

Documents
Sent Via

EDOCS

Order
Number

File #

366

NB-10486-23

Signing Date

08/07/2023 12:00 pm

Signer(s)

Signer
Contact #

Property
Address

Signing
Address

Edward Brett Knight / Melanie C.
Knight
6199922024

8850 Weston Rd
Santee, CA 92071

8850 Weston Rd
Santee, CA 92071

Signing Type

Seller Only

Scanbacks

Required

Loan Officer

Name

Phone

Email

Special Instructions

Seller's will complete separate tax forms and wire instructions.

Our Client's Standard Instructions

1.  For a successful signing, please see below:

2.  Assigned Notary must contact Signer, within 1 hour of receiving the order, to

confirm/schedule signing appointment and address. This lets us know that you have accepted the

 
signing order.  Otherwise, the signing will be re-assigned.

3.  Signed docs must be dropped off at Fed Ex or UPS after signing appt for next day delivery.

 DO NOT wait for approval on scans, unless otherwise instructed to do so.

4.  For out-of-state (California) notaries: Please use the California Acknowledgement or Jurat provided
with the documents, as California recorder’s offices will NOT accept acknowledgements or jurats from
other states. Failure to complete the Acknowledgement or Jurat provided will delay the
transaction. Ensure notary stamp/seal is clear and legible. Do not stamp over wording or signatures. Ink
stamps only. Please do not change any verbiage in the notary sections. Please make certain
that your stamp and/or seal are not stamped or embossed over any typed verbiage. Your seal
must be VERY clear. Do not change the state of “California” where it states, “I certify under
Penalty of Perjury under the laws of the State of California that the foregoing paragraph is
true and correct”. If you have to make any corrections to anything you write in the notary
section, please make certain to line through it and place your initials. Please make certain to
print and sign your name exactly the way it appears in your Notary commission.
5.  Escrow Instructions - Important to READ throughly before proceeding to the signing appt.  
6.  Notary to use BLUE INK (not purple) unless otherwise instructed in Closing Instructions.
7.  Documents - CANNOT be signed before the date on the Deed of Trust/Mortgage.  Please verify once

you receive the documents.  If docs are dated after your scheduled appointment date, please let us know
immediately.

8.  Point of Contact - For questions on escrow documents or escrow related questions, Contact the Escrow
Officer(s) listed, but NOT questions on the loan documents.  Those questions need to be directed to the
Loan Officer.  Contact Elite Signing Inc. if you have concerns to who to contact.

9.  Trustee - Borrowers/Sellers should sign their name only and  DO NOT have them write any trustee

verbiage.

10.  Deed - Ensure notary stamp/seal is clear and legible.  Do not stamp over wording or signatures.  Ink

stamps only; Embossed stamps are not accepted. Please do not change any verbiage in the notary
sections.  Please make certain that your stamp and/or seal are not stamped or embossed
over any typed verbiage.  Your seal must be VERY clear.  Do not change the state of
“California” where it states, “I certify under Penalty of Perjury under the laws of the State of
California that the foregoing paragraph is true and correct”.  If you have to make any
corrections to anything you write in the notary section, please make certain to line through it
and place your initials. Please make certain to print and sign your name exactly the way it
appears in your Notary commission.

11.  Notice of Right to Cancel form (Refinance Loans) - If included in the package, be sure to correctly
fill in the form and have the borrower(s) initial next to the filled in dates. If dates are pre-populated,
please make sure the DATE of Transaction and Rescission Dates are correct.  If not correct, have the
borrower(s) cross out, correct, and initial.  If dates are missing, have the borrower add the missing dates,
and add their initials.

12.  Preliminary Change of Ownership Report (PCOR form) - If it is in the package, must be
completed by the Buyer!  Buyer needs to take a moment to read through the form and
complete ALL SECTIONS correctly. Their property taxes may be placed on the line by what
they do or do not complete.  Escrow does not have the authority to complete, and the form
will be rejected if not completed.

13.  Patriot Act Identification Form - Is to be completed by Notary if provided in pkg.  Some lenders

require 2 forms of identification.  Please check the form for instructions.

14.  Uniform Residential Loan Application - The top of page 1 must be signed regardless, if it is a joint

application or not.  At minimum, form also requires signature/date under section IX Acknowledgment &
Agreement and the Continuation Sheet page at the bottom.

15.  Important- Make sure the buyers/sellers sign and date wherever there is a  "Received, Read &

Approved" stamp.

16.  Print - Documents must be printed in correct letter/legal size.  Use

https://www.notaryrotary.com/mc/pdfsorter.asp to determine page size.  Print a second set to leave
with Signer(s).

17.  Please do not put a rubber band around documents.  Escrow needs to scan documents and they

need to be in good condition.

18.  NOTARY MUST WEAR MASK AND G

LOVES. PLEASE DO NOT ACCEPT SIGNING IF YOU ANSWER
'YES' TO THE FOLLOWING: 1) Have you or household family members returned from international
travel within the last 14 days? 2) Have you or household family members had close contact with or cared
for someone diagnosed with COVID-19 within the last 14 days? 3) Have you or household family members
experienced any cold or flu-like symptoms in the last 14 days (fever, cough, sore throat, respiratory

illness, difficulty breathing)?

Our Payment Policy

Notaries are paid on the 15th and 30th of each month for invoices that have been paid by customer.

```

This should clarify the definitions of the fields and help ensure the correct values are extracted from the provided text.