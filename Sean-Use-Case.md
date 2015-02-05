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
Precondition | Input information conrrectly  | 
Postcondition | Claim is added to list and displayed|
Basic Flow 1| Enter claim name, description, ....|
2| Press return button or add expense button|
3| System displays information or goes to add expense|
Exception 1| Claim name already exists |
1.1| Display message telling user claim name already exists|
1.2| Give user option to change name or discard claim
2|Empty name field |
2.1 |System displays message telling user to enter name  
##### Use Case 2: UserAddTag
|||
|----:|-----|
|Name | UserAddTag|
|Actor | User|
Goal | Add a tag to a claim | 
Trigger | User select add tag function| 
Precondition | User wants to add a tag | 
Postcondition | Tag is added to claim|
Basic Flow 1| Enter tag name or select from list of current tags|
2| System displays tag with claim information|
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
