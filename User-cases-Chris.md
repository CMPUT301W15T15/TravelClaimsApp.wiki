* **Chris:**
* UserRemoveTag
* UserRenameTag
* UserFilterTag
* UserFlagExpense
* UserTakePhotoOfReceipt
* UserViewReciept
* UserDeletePhoto
##### userRemoveTag
|||
|----:|-----|
|Name | userRemoveTag|
|Actor | User|
Goal | To remove tag | 
Trigger | User select remove tag | 
precondition | select a claim with tag on it  | 
postcondition | the claim no longer has tag |
Basic Flow|
1| Long click the claim you want to remove the tag|
2| Pop up menu and select option named remove tag|
3| Click "Remove tag" |
4| System present that tag has been removed|
Exception||
1|claim does not have a tag.
1.1| display message that telling user there is no tag on the claim
##### userRenameTag
|||
|----|-----|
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
1|claim does not have a tag.|
1.1| display message that telling user there is no tag on the claim|

##### userFilterTag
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
2| Unfold the menu with list of options|
3| Click the one or more name of tag that user want to see |
4| System present a list of claims with those tags |
Exception||
2| There are no any tags added into the menu.
2.1|Display a message that telling the user that there is no any tag.
2.2|All claims don't have any tags but there are tags in the menu.
2.3|Display the message that telling the user that there is tag on any claim.

##### userFlagExpense
|||
|----:|-----|
|Name | userFlagExpense|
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
2| There are no any tags added into the menu.
2.1|Display a message that telling the user that there is no any tag.
2.2|All claims don't have any tags but there are tags in the menu.
2.3|Display the message that telling the user that there is tag on any claim.