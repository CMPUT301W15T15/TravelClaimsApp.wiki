* **Chris:**
* UserRemoveTag
* UserRenameTag
* UserFilterTag
* UserFlagExpense
* UserTakePhotoOfReceipt
* UserViewReciept
* UserDeletePhoto

|||
|----:|-----|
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
|----:|-----|
|Name | userRenameTag|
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
1|claim does not have a tag.

|||
|----:|-----|
|Name | userFilterTag|
|Actor | User|
Goal | To show the claims with a specific tag that user selected| 
Trigger | User select one or more tags | 
precondition | at lest one claim with tag on it  | 
postcondition | display a listview for claims with that tag |
Basic Flow|
1| Click filter button|
2| unford the menu with list of options|
3| Click the one or more name of tag that user want to see |
4| System present a list of claims with thoses tags |
Exception||
2| There are no any tags added into the menu.
2.2|All claims don't have any tags.
