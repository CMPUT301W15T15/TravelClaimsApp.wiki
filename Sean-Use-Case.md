UserAddExpense
* UserAddTag
* UserDeleteExpense
* UserDeleteClaim
* UserEditClaim
* UserEditExpense

##### Use Case 1 Example
|||
|----|-----|
|Name | addClaim|
|Actor | User|
Goal | add a claim | 
Trigger | User select add claim  | 
Precondition | Input information conrrectly  | 
Postcondition | display information into a ListView |
Basic Flow 1| Enter claim name, description, ....|
2| Press return button or add expense button|
3| System displays information or goes to add expense|
Exception 1| Claim name already exists |
1.1| Display message telling user claim name already exists|
1.2| Give user option to change name or discard claim
2|Empty name field |
2.1|System displays message telling user to enter name  