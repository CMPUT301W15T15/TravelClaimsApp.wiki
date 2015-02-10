* UserSubmitClaim
* UserApproverViewApprove
* userApproverViewClaim (same process as View Approve without no reject or approve button)
* userApproverViewReceipt 
* userApproverCommentsClaim
* userApproverReturnsClaim
* userApprovesApprovesClaim

note draft:
budget:beyond budget, approver will receive warning.
submit can choose department boss.
no need approve or claimer account. (claimer->boss->boss)
supervisor can edit claim details after approving.


|||
|----|-----|
|Name | userSubmitClaim|
|Actor | Claimer|
|Goal | submit one or more claimer | 
|Trigger | User select remove tage | 
precondition | select a claim with all valid information | 
postcondition | this claim cannot be modified after being submitted |
Basic Flow|
1| click submit botton|
2| pop up all claims|
3| choose all claims which need to be submitted|
4| presss submit|
Exception||
1|claim has no valid information.


|||
|----|-----|
|Name | UserApproverViewApprove|
|Actor | Approver |
|Goal | approve submitted claims | 
|Trigger | press one claim which need to be approved | 
precondition | information all valid, and submit date is in the rule | 
postcondition | this claim cannot be modified forever, record in the database |
Basic Flow|
1| press waiting list|
2| show all submitted claim, sorted by start date of the travel |
3| choose the claim |
4| show all information about this claim |
5| on the bottom of the screen, choose reject or approve. |
6| choose or fill in approve or reject comments. |
7| press done |
Exception||
3| pop-up warning if one or more expense item is out of budget 


|||
|----|-----|
|Name | userApproverViewClaim|
|Actor | Approver |
|Goal | see and approve submitted claims | 
|Trigger | press one claim which need to be approved | 
precondition | information all valid, and submit date is in the rule | 
postcondition | this claim cannot be modified forever, record in the database |
Basic Flow|
1| press waiting list|
2| show all submitted claim, sorted by start date of the travel|
3| show all information about this claim|
4| on the bottom of the screen, choose reject or approve. |
Exception||
3| pop-up warning if one or more expense item is out of budget 


|||
|----|-----|
|Name | userApproverViewReceipt |
|Actor | Approver |
|Goal | see each expense item details and Receipt | 
|Trigger | approver press the expense item when they enter the claim which is after the view of userApproverViewClaim| 
precondition | this expense is valid and with Receipt | 
postcondition | return to expense item list |
Basic Flow|
1| press one expense item |
2| show all detail of this expense item in new view with Receipt |
4| choose return  |
Exception||
1| no exception

|||
|----|-----|
|Name | userApproverCommentsClaim |
|Actor | Approver |
|Goal | add comments before approve or reject | 
|Trigger | choose claim which need to be approved or rejected | 
precondition | all information is valid | 
postcondition | rejected or approved claim has comments written by claimer's boss |
Basic Flow|
1| press one claim|
2| add comments at bottom text field|
3| click reject or approve |
Exception||
3| if choose reject, comment cannot be null 

|||
|----|-----|
|Name | userApproverReturnsClaim |
|Actor | Approver |
|Goal | return the claim and mark a returned status | 
|Trigger | approver press reject(return) button | 
precondition | claim is a submitted claim | 
postcondition | claim is returned and has returned status with approver name |
Basic Flow|
1| press reject(return) button |
2| claim is returned with returned status with approver name |
3| claimer can edit again |
Exception||
2| no exception

|||
|----|-----|
|Name | userApproverApprovesClaim |
|Actor | Approver |
|Goal | approve the claim and mark a returned status | 
|Trigger | approver press approve button | 
precondition | claim is a submitted claim | 
postcondition | claim is approved and has approved status with approver name |
Basic Flow|
1| press reject(return) button |
2| claim is returned with returned status with approver name |
3| claime cannot be edited forever |
Exception||
2| no exception