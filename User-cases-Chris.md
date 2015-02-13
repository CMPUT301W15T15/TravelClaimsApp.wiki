Use Cases 15-21

* **Chris:**
* UserRemoveTag
* UserRenameTag
* UserFilterTag
* UserFlagExpense
* UserTakePhotoOfReceipt
* UserViewReciept
* UserDeletePhoto

##### userRemoveTag
###### TestID: tagListTest-removeTagTest 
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
4| System present that tagUserDeletePhoto
 has been removed|
Exception||
1|claim does not have a tag.
1.1| display message that telling user there is no tag on the claim

##### userRenameTag
###### TestID: tagList-renameTagTest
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
3| This expense item has already been flaged.
3.1|Display a message that telling the user this expense item has already flaged.

#####UserTakePhotoOfReceipt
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


#####UserViewReciept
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

#####UserDeletePhoto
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
