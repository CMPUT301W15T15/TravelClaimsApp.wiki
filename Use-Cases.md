Use Cases will go here:

##### 1. Use Case: UserAddClaim
|||
|----:|-----|
|Name | UserAddClaim|
|Actor | User|
Goal | add a claim | 
Trigger | User selects add claim| 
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
##### 2. Use Case 2: UserDeleteClaim
|||
|----:|-----|
|Name | UserDeleteClaim|
|Actor | User|
Goal | Delete a claim from current claim list | 
Trigger | User select delete claim| 
Precondition | Claim exists| 
Postcondition | Claim is deleted from list|
Basic Flow 1| Claim is selected to be deleted by user|
2| System displays new list after deletion|
Exception 1||
##### Use Case 3: UserEditClaim
|||
|----:|-----|
|Name | UserEditClaim|
|Actor | User|
Goal | Edit a claim from current claim list | 
Trigger | User selects edit claim| 
Precondition | User knows what they want to change, and claim is editable| 
Postcondition | User changes are made to the claim|
Basic Flow 1| System displays edit/add claim view|
2| User chooses to either make a change or not to make a change|
3| User exits edit/add claim view|
Exception 2| User changes name to be blank or duplicate of another claim|
2.1|Systems undo's changes and prompts user to enter new claim name|
2.2|User changes claim end-date to be before claim start date|
2.3|System undo's changes and prompts user to enter new end-date or start date|
2.4|User changes claim start-date to be after claim end date|
2.5|System undo's changes and prompts user to enter new end-date or start date|
##### Use Case 4: UserAddExpense
######Tests: AddExpenseTest#1
|||
|----:|-----|
|Name | UserAddExpense|
|Actor | User|
Goal | Add a expense item to a claim | 
Trigger | User selects add expense| 
Precondition | User has a expense to add, claim exists and claim is in editable status| 
Postcondition | Expense is added to claim|
Basic Flow 1| System displays add/edit expense view|
2| User enters expense information|
3| User chooses to exit add/edit expense view|
4| System displays updated expense list|
Exception 2| Expense name already exists |
2.1| System prompts user to change name|
2.2| Expense name is left blank|
2.3|System prompts user to input expense name|
##### Use Case 5: UserDeleteExpense
|||
|----:|-----|
|Name | UserDeleteExpense|
|Actor | User|
Goal | Delete a expense item from a claim | 
Trigger | User selects delete expense| 
Precondition | User has a expense to add, claim exists and claim is in editable status| 
Postcondition | Expense is deleted from claim|
Basic Flow 1| User selects the expense to be deleted|
2| System deletes expense and displays new expense list|
Exception | |
##### Use Case 6: UserEditExpense
|||
|----:|-----|
|Name | UserEditExpense|
|Actor | User|
Goal | Edit a expense from current claim | 
Trigger | User selects edit expense| 
Precondition | User knows what they want to change, and claim is editable| 
Postcondition | User changes are made to the expense|
Basic Flow 1| System displays edit/add expense view|
2| User chooses to either make a change or not to make a change|
3| User exits edit/add expense view|
Exception 2| User changes name to be blank or duplicate of another expense|
2.1|Systems undo's changes and prompts user to enter new claim name|
 
##### Use Case 7: UserAddTag
##### Test number: # tagListTest-addTagTest #1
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
4| System displays claim with tag|
Exception | |

##### Use Case 8: UserRemoveTag
###### TestID: tagListTest-removeTagTest 
|||
|----:|-----|
|Name | UserRemoveTag|
|Actor | User|
Goal | To remove tag | 
Trigger | User select remove tag | 
precondition | select a claim with tag on it  | 
postcondition | the claim no longer has tag |
Basic Flow|
1| Long click the claim you want to remove the tag|
2| Pop up menu and select option named remove tag|
3| Click "Remove tag" |
4| System present that tagUserDeletePhoto
 has been removed|
Exception||
1|claim does not have a tag.
1.1| display message that telling user there is no tag on the claim

##### Use Case 9: UserRenameTag
###### TestID: tagList-renameTagTest
|||
|----:|-----|
|Name | UserRenameTag|
|Actor | User|
Goal | To rename a tag on a claim| 
Trigger | User select rename tage | 
precondition | seclect a claim with tag on it  | 
postcondition | the claim  with a tag |
Basic Flow|
1| Long click the claim you want to rename the tag|
2| Pop up menu|
3| Click "Remove tag" from the menu|
4| System present that tag has been removed|
Exception||
1|claim does not have a tag.|
1.1| display message that telling user there is no tag on the claim|

##### Use Case 10: UserFilterTag
|||
|----:|-----|
|Name | UserFilterTag|
|Actor | User|UserDeletePhoto
Goal | To show the claims with a specific tag that user selected| 
Trigger | User select one or more tags | 
precondition | at lest one claim with tag on it  | 
postcondition | display a listview for claims with that tag |
Basic Flow|
1| Click filter button|
2| Unfold the menu with list of options|
3| Click the one or more name of tag that user want to see |
4| System present a list of claims with those tags |
Exception||
2| There are no any tags added into the menu.
2.1|Display a message that telling the user that there is no any tag.
2.2|All claims don't have any tags but there are tags in the menu.
2.3|Display the message that telling the user that there is no tag on any claim.

##### Use Case 11: UserFlagExpense
|||
|----:|-----|
|Name | UserFlagExpense|
|Actor | User|
Goal | To flag important expense| 
Trigger | User select flag the expense| 
precondition | the expense item has not flaged  | 
postcondition |the expense item has flaged and display this expense in flag listView |
Basic Flow|
1| Long click the expense item user want to flag|
2| Pop up menu with list of options|
3| Click "flag" |
4| System present the expense item has flaged |
Exception||
3| This expense item has already been flaged.
3.1|Display a message that telling the user this expense item has already flaged.

##### Use Case 12: UserTakePhotoOfReceipt
######TestID:takePhotoTest-takePhotoTest
|||
|----:|-----|
|Name | UserTakePhotoOfReceipt|
|Actor | User|
Goal | to take photo and add on the expense detail| 
Trigger | click button and take photo| 
precondition | the expense does not contain photo | 
postcondition |the expense contain phtot and user is abble to check the photo |
Basic Flow|
1| Click on "photo" button|
2| system launch the camera|
3| taking a photo of the receipt|
4| System start aotomatically compress the size under 65536 bytes |
5| System present the photo is added into the expense |
Exception||
1| the photo is already exits.
1.1|Display a message that telling the user "if you want replace the photo please press yes."
2|Camera errors
2.1| relaunch the campera app


##### Use Case 13: UserViewReciept
######TestID:takePhotoTest-viewPhotoTest
|||
|----:|-----|
|Name | UserViewReciept|
|Actor | User|
Goal | to check the receipt| 
Trigger | click on the picture| 
precondition | the expense has a photo attach on the expense already| 
postcondition |open the picture in a large view|
Basic Flow|
1| Click on an expense and showing the detial of the expense|
2| click on the picture icon|
3| system enlarge the photo of the receipt|
Exception||
1| there is no photo attach on the expense.
1.1|click on "photo" and add a picture of receipt

##### Use Case 14: UserDeletePhoto
######TestID:takePhotoTest-deletePhotoTest
|||
|----:|-----|
|Name | UserDeletePhoto|
|Actor | User|
Goal | to remove the photo from the expense| 
Trigger | select the photo| 
precondition |the expense has to have a photo attached on| 
postcondition |the expense does not have photo |
Basic Flow|
1| Long click on the picture
2| pop up a option menu|
3| select remove|
4| System present the photo delete from the expense |
Exception||
1| the photo is already exits.
1.1|Display a message that telling the user "if you want replace the photo please press yes."
