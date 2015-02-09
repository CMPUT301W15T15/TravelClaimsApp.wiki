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
1|claim does not have a tag.

|||
|----|-----|
|Name | userSubmitClaim|
|Actor | Claimer|
|Goal | submit one or more claimer | 
|Trigger | User select remove tage | 
precondition | seclect a claim with tag on it  | 
postcondition | the claim no longer has tag |
Basic Flow|
1| Long click the claim you want to remove the tag|
2| Pop up menu and select option named remove tag|
3| Click "Remove tag" |
4| System present that tag has been removed|
Exception||
1|claim does not have a tag.

|||
|----|-----|
|Name | userSubmitClaim|
|Actor | Claimer|
|Goal | submit one or more claimer | 
|Trigger | User select remove tage | 
precondition | seclect a claim with tag on it  | 
postcondition | the claim no longer has tag |
Basic Flow|
1| Long click the claim you want to remove the tag|
2| Pop up menu and select option named remove tag|
3| Click "Remove tag" |
4| System present that tag has been removed|
Exception||
1|claim does not have a tag.

|||
|----|-----|
|Name | userSubmitClaim|
|Actor | Claimer|
|Goal | submit one or more claimer | 
|Trigger | User select remove tage | 
precondition | seclect a claim with tag on it  | 
postcondition | the claim no longer has tag |
Basic Flow|
1| Long click the claim you want to remove the tag|
2| Pop up menu and select option named remove tag|
3| Click "Remove tag" |
4| System present that tag has been removed|
Exception||
1|claim does not have a tag.

