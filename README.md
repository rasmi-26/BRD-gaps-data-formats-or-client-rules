# BRD-gaps-data-formats-or-client-rules
BRD gaps, data formats or client rules
A. BRD
GapsWhen several technicians are free for one job, should we assign the one with the fewest jobs that day? Yes/No
Can a 3-hour job like AC fitting cross two slots, for example 11-1 and 1-3? Yes/No
How many days in advance can a customer book? Please give the number of days.Can a customer book for the same day? Yes/No. 
If yes, how many hours before the slot?The slots are 9-11 to 5-7, but some technicians work 10-7 and some 9-6. Should a technician get only those slots which are fully inside his working hours? Yes/No
For booking, should the customer select the area from the list of 8 areas, or enter a pincode? Please confirm one.
If pincode is to be used, please share the pincode list for the 8 areas.
What address details are compulsory: house/flat number, street, landmark and pincode? Yes/No
For how many minutes will the OTP be valid? Please give the number.
What are the exact job statuses in order? For example: Booked, Assigned, On the way, Reached, Work started, Completed. Please confirm.
Is "Pending part" a job status in the new system? Yes/No. If yes, after how many days should the job be closed if the part does not come?
Can the customer approve only some items of an estimate and reject the others? Yes/No
If the customer declines the estimate, is only the visit fee charged? Yes/NoCan the technician send a revised estimate after the customer declines? Yes/No
Is GST or any other tax to be added on the bill? Yes/No. If yes, please give the percentage.
The visit fee is adjusted in the first hour of labour. Please confirm with one example amount.
If the customer cancels less than 2 hours before, or is not at home, is the full visit fee charged? Yes/No
For a free revisit, if the same technician is not available, can another certified technician be sent? Yes/No
In a free revisit, if a new part is needed, will the customer pay only for the part? Yes/No
Are before and after photos compulsory to close a job? Yes/No
For the day summary, after how many minutes will a job be counted as a late start? 
Please give the number.Should the reminder be shown only on screen, or also sent by email? Please confirm one.
B. Data
S103 Drain block is coming twice, with visit fee Rs 249 and Rs 299. Which one is correct?
S204 Geyser fitting has visit fee written as "on visit". What fee should be shown to the customer before booking?
S104 Tank cleaning has no time given. How many minutes should we take?
S202 Fan fitting and S403 Water purifier have no warranty given. Is the warranty 30 days for both? Yes/No
Some technicians have weekly off blank. Does blank mean no weekly off, or is the off day missing? Please confirm.
Some technicians have the skill but CERTIFIED_FOR is blank. Should we treat them as not certified? Yes/No
In SERVICES, CERT_NEEDED is blank for S204 Geyser fitting, S301 AC service and S302 AC not cooling, but Rule 1 says all Electrical and AC jobs need a certified technician. Should we apply the certificate rule to these three also? Yes/No
Should we load only SERVICES and TECHNICIANS, and keep JOBS only for testing? Yes/No
C. Client 
RulesIs there any exception to the certificate rule for Electrical and AC jobs? Yes/No
Can the dispatch desk change the assigned technician only before the technician starts travelling? Yes/No
Travel time is 30 minutes between areas and 10 minutes within the same area. Should this block the next slot if the technician cannot reach on time? Yes/No
Should the job card and day sheet in the system look exactly like the paper formats shared by you? Yes/No
On the bill, should we show job number, date and slot, customer, area, technician, items, visit fee and total? Yes/No
