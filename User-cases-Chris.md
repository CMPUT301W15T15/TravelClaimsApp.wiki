* **Chris:**
* UserRemoveTag
* UserRenameTag
* UserFilterTag
* UserFlagExpense
* UserTakePhotoOfReceipt
* UserViewReciept
* UserDeletePhoto

|||
|----|-----|
|Name | userRemoveTag|
|Actor | User|
Goal | To remove tag | 
Trigger | User select remove tage | 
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
|Name | userRenameTag|
|Actor | User|
Goal | To rename a tag on a claim| 
Trigger | User select rename tage | 
precondition | seclect a claim with tag on it  | 
postcondition | the claim  with a tag |
1| Long click the claim you want to rename the tag|
2| Pop up menu|
3| Click "Remove tag" from the menu|
4| System present that tag has been removed|
Exception||
1|claim does not have a tag.
