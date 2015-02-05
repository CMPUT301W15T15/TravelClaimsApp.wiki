UserAddExpense
* UserAddTag
* UserDeleteExpense
* UserDeleteClaim
* UserEditClaim
* UserEditExpense

##### Use Case 1: UserAddClaim
|||
|----:|-----|
|Name | UserAddClaim|
|Actor | User|
Goal | add a claim | 
Trigger | User select add claim  | 
Precondition | User has a claim they want to enter| 
Postcondition | Claim is added to list and displayed|
Basic Flow 1| System displays add/edit claim view|
2| User enters information|
3|User chooses to leave edit/add claim view|
4| System displays next view|
Exception 1| Claim name already exists |
1.1| Display message telling user claim name already exists|
1.2| Give user option to change name or discard claim
3|Empty name field |
3.1 |System displays message telling user to enter name  
##### Use Case 2: UserAddTag
|||
|----:|-----|
|Name | UserAddTag|
|Actor | User|
Goal | Add a tag to a claim | 
Trigger | User select add tag function| 
Precondition | User wants to add a tag| 
Postcondition | Tag is added to claim|
Basic Flow 1| System displays add tag view |
2| User selects tag from list of current or enters new tag name|
3| User selects add tag|
3| System displays tag with claim information|
Exception | |
##### Use Case 3: UserDeleteClaim
|||
|----:|-----|
|Name | UserDeleteClaim|
|Actor | User|
Goal | Delete a claim from current list | 
Trigger | User select delete claim function| 
Precondition | Claim exists and is in progress| 
Postcondition | Claim is deleted from list|
Basic Flow 1| Claim is selected to be deleted by user|
2| System removes claim from current list|
Exception 1||
