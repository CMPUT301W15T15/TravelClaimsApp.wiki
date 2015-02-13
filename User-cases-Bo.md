Use Cases 8-14
* UserSubmitClaim
* UserApproverViewApprove
* userApproverViewClaim (same process as View Approve without no reject or approve button)
* userApproverViewReceipt 
* userApproverCommentsClaim
* userApproverReturnsClaim (same process as CommentsClaim)
* userApprovesApprovesClaim (same process as CommentsClaim)

note draft:
budget:beyond budget, approver will receive warning.
submit can choose department boss.
no need approve or claimer account. (claimer->boss->boss)
supervisor can edit claim details after approving.


|||
|----:|-----|
||US07.01.01 US07.02.01 US07.03.01 US07.04.01 US07.05.01
|Name | userSubmitClaim|
|Actor | user|
|Goal | submit one or more claimer | 
|Trigger | User select claimers | 
precondition | select a claim with all valid information | 
postcondition | this claim cannot be modified after being submitted |
Basic Flow|
1| choose claim by press |
2| view claim details|
3| press edit/submit/tag button on the buttom |
Exception||
3.1| if choose submit, show visual warning when some information is invalid or incomplete.|
3.2| if claim status is submitted or approved, cannot edit or submit except tag button|
3.3| if claim status is returned or process, can edit or submit|


|||
|----|-----|
||US08.01.01 US08.02.01 US08.03.01
|Name | UserApproverViewApprove|
|Actor | Approver |
|Goal | approve submitted claims | 
|Trigger | press one claim which need to be approved | 
|precondition | information all valid, and submit date is in the rule | 
|postcondition | show all information about the claim and expense details|
|Basic Flow|
1| press waiting list|
2| show all submitted claim for approval purpose with details(name, date, destination,claim status,total currency,approver name) sorted by start date of the travel |
3| choose one claim |
4| show all information about this claim in most details|
5| also show list of expense items below |
Exception||
| 


|||
|----|-----|
||US08.04.01 US08.05.01 
|Name | userApproverViewReceipt |
|Actor | Approver |
|Goal | see each expense item details and Receipt | 
|Trigger | press one expense item | 
precondition | this expense is valid | 
postcondition | view receipt |
Basic Flow|
1| press one expense item |
2| show all detail of this expense item in new view with Receipt |
3| press return, go back to expense item list |
Exception||
2| if no receipt, show no receipt mark | 

|||
|----|-----|
||US08.06.01 US08.07.01 US08.08.01
|Name | userApproverCommentsClaim |
|Actor | Approver |
|Goal | add comments before approve or reject | 
|Trigger | enter one claim ready to approve or return | 
precondition | all information is valid | 
postcondition | return or approve claim with comments written by approver |
Basic Flow|
1| press one claim|
2| add comments at bottom text field|
3| click return or approve |
4| change claim status |
Exception||
3.1| if choose return, comment cannot be null |
3.2| cannot return or approve the claim which has been approved |
3.3| if claim status was returned or approved, cannot approve or return |
