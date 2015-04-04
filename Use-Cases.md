# Table of Contents
1. [UserAddClaim](#useraddclaim)
2. [UserDeleteClaim](#userdeleteclaim)
3. [UserEditClaim](#usereditclaim)
4. [UserAddExpense](#useraddexpense)
5. [UserDeleteExpense](#userdeleteexpense)
6. [UserEditExpense](#usereditexpense)
7. [UserAddTag](#useraddtag)
8. [UserRemoveTag](#userremovetag)
9. [UserRenameTag](#userrenametag)
10. [UserFilterTag](#userfiltertag)
11. [UserFlagExpense](#userflagexpense)
12. [UserTakePhotoOfReceipt](#usertakephotoofreceipt)
13. [UserViewReceipt](#userviewreceipt)
14. [UserDeletePhoto](#userdeletephoto)
15. [UserSubmitClaim](#usersubmitclaim)
16. [ApproverViewClaim](#approverviewclaim)
17. [ApproverViewReceipt](#approverviewreceipt)
18. [ApproverCommentsClaim](#approvercommentsclaim)
19. [UserAddDestination](#useradddestination)
20. [UserAddDestinationGeoLocation](#useradddestinationgeolocation)
21. [UserAddExpenseGeoLocation](#useraddexpensegeolocation)
22. [UserSetHomeGeolocation](#usersethomegeolocation)
23. [UserViewsGeolocations](#userviewsgeolocations)


## UserAddClaim
|Use Case 1||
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
|Test Cases|AddClaimTest#1, AddClaimTest#3, ClaimListViewTest#1-3|
|User Stories|US01.01.01, US02.01.01, US02.02.01|

## UserDeleteClaim
|Use Case 2||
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
|Test Cases|AddClaimTest#2|
|User Stories|US01.05.01|

## UserEditClaim
|Use Case 3||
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
|Test Cases|EditClaimTest#1-5, EditClaimActivityUITest#1-5|
|User Stories|US01.04.01, US01.06.01, US01.02.01|

## UserAddExpense
|Use Case 4||
|----:|-----|
|Name | UserAddExpense|
|Actor | User|
Goal | Add a expense item to a claim | 
Trigger | User selects add expense| 
Precondition | User has a expense to add, claim exists and claim is in editable status| 
Postcondition | Expense is added to claim and displayed in expense list|
Basic Flow 1| System displays add/edit expense view|
2| User enters expense information|
3| User chooses to exit add/edit expense view|
4| System displays updated expense list|
Exception 2| Expense name already exists |
2.1| System prompts user to change name|
2.2| Expense name is left blank|
2.3|System prompts user to input expense name|
|Test Cases|AddExpenseTest#1, ExpenseListViewTest#1|
|User Stories|US04.01.01, US04.05.01|

## UserDeleteExpense
|Use Case 5||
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
|Test Cases|AddExpenseTest#2|
|User Stories|US04.07.01|

## Use Case: UserEditExpense
|Use Case 6||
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
|Test Cases|EditExpenseTest#1, EditExpenseUITest#1-5|
|User Stories|US04.02.01, US04.03.01, US04.06.01|
 
## UserAddTag
|Use Case 7||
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
|Test Cases|tagListTest#1|
|User Stories|US03.01.01|

## UserRemoveTag
|Use Case 8||
|----:|-----|
|Name | UserRemoveTag|
|Actor | User|
Goal | To remove tag | 
Trigger | User select remove tag | 
Precondition | select a claim with tag on it  | 
Postcondition | the claim no longer has tag |
Basic Flow 1| Long click the claim you want to remove the tag|
2| Pop up menu and select option named remove tag|
3| Click "Remove tag" |
4| System present that tagUserDeletePhotohas been removed|
Exception 1|claim does not have a tag.
1.1| display message that telling user there is no tag on the claim
|Test Cases|tagListTest#2|
|User Stories|US03.02.01US03.02.01|

## UserRenameTag
|Use Case 9||
|----:|-----|
|Name | UserRenameTag|
|Actor | User|
Goal | To rename a tag on a claim| 
Trigger | User select rename tage | 
Precondition | seclect a claim with tag on it  | 
Postcondition | the claim  with a tag |
Basic Flow 1| Long click the claim you want to rename the tag|
2| Pop up menu|
3| Click "Remove tag" from the menu|
4| System present that tag has been removed|
Exception 1|claim does not have a tag.|
1.1| display message that telling user there is no tag on the claim|
|Test Cases|tagListtest#3|
|User Stories|US03.02.01|

## UserFilterTag
|Use Case 10||
|----:|-----|
|Name | UserFilterTag|
|Actor | User|UserDeletePhoto
Goal | To show the claims with a specific tag that user selected| 
Trigger | User select one or more tags | 
Precondition | at lest one claim with tag on it  | 
Postcondition | display a listview for claims with that tag |
Basic Flow 1| Click filter button|
2| Unfold the menu with list of options|
3| Click the one or more name of tag that user want to see |
4| System present a list of claims with those tags |
Exception 2| There are no any tags added into the menu.
2.1|Display a message that telling the user that there is no any tag.
2.2|All claims don't have any tags but there are tags in the menu.
2.3|Display the message that telling the user that there is no tag on any claim.
|Test Cases|FilterTagTest#1|
|User Stories|US03.03.01|

## UserFlagExpense
|Use Case 11||
|----:|-----|
|Name | UserFlagExpense|
|Actor | User|
Goal | To flag important expense| 
Trigger | User select flag the expense| 
Precondition | the expense item has not flaged  | 
Postcondition |the expense item has flaged and display this expense in flag listView |
Basic Flow 1| Long click the expense item user want to flag|
2| Pop up menu with list of options|
3| Click "flag" |
4| System present the expense item has flaged |
Exception 3| This expense item has already been flaged.
3.1|Display a message that telling the user this expense item has already flaged.
|Test Cases|FlagExpenseTest#1|
|User Stories|US04.04.01|

## UserTakePhotoOfReceipt
|Use Case 12||
|----:|-----|
|Name | UserTakePhotoOfReceipt|
|Actor | User|
Goal | to take photo and add on the expense detail| 
Trigger | click button and take photo| 
Precondition | the expense does not contain photo | 
Postcondition |the expense contain phtot and user is abble to check the photo |
Basic Flow 1| Click on "photo" button|
2| system launch the camera|
3| taking a photo of the receipt|
4| System start aotomatically compress the size under 65536 bytes |
5| System present the photo is added into the expense |
Exception 1| the photo is already exits.
1.1|Display a message that telling the user "if you want replace the photo please press yes."
2|Camera errors
2.1| relaunch the campera app
|Test Cases|takePhotoTest#1|
|User Stories|US06.01.01|

## UserViewReceipt
|Use Case 13||
|----:|-----|
|Name | UserViewReceipt|
|Actor | User|
Goal | to check the receipt| 
Trigger | click on the picture| 
Precondition | the expense has a photo attach on the expense already| 
Postcondition |open the picture in a large view|
Basic Flow 1| Click on an expense and showing the detial of the expense|
2| click on the picture icon|
3| system enlarge the photo of the receipt|
Exception 1| there is no photo attach on the expense.
1.1|click on "photo" and add a picture of receipt
|Test Cases|takePhotoTest#3|
|User Stories|US06.02.01|

## UserDeletePhoto
|Use Case 14||
|----:|-----|
|Name | UserDeletePhoto|
|Actor | User|
Goal | to remove the photo from the expense| 
Trigger | select the photo| 
Precondition |the expense has to have a photo attached on| 
Postcondition |the expense does not have photo |
Basic Flow 1| Long click on the picture
2| pop up a option menu|
3| select remove|
4| System present the photo delete from the expense |
Exception 1| the photo is already exits.
1.1|Display a message that telling the user "if you want replace the photo please press yes."
|Test Cases|takePhotoTest#2|
|User Stories|US06.03.01|

## UserSubmitClaim
|Use Case 15||
|----:|-----|
|Name | UserSubmitClaim|
|Actor | User|
|Goal | Submit a claim| 
|Trigger | User selects submit claim| 
Precondition | Claim exists and user wants to submit| 
Postcondition | Claim sent to approver. This claim cannot be modified after being submitted |
Basic Flow 1| Choose claim by clicking |
2| View claim details|
3| Press submit button |
4| System displays claim as submitted|
Exception 3.1| If choose submit, and some information is invalid or incomplete.|
|3.2| Display dialog telling user that claim has some fields incomplete|
|3.3| User can choose to submit incomplete claim or cancel|
|Test Cases|UserSubmitTest #1, SubmitStatusTest #1, SubmitStatusTest #2|
|User Stories|US07.01.01, US07.02.01|

## ApproverViewClaim
|Use Case 16||
|----:|-----|
|Name | ApproverViewClaim|
|Actor | Approver |
|Goal | approve submitted claims | 
|Trigger | press one claim which need to be approved | 
|Precondition | information all valid, and submit date is in the rule | 
|Postcondition | show all information about the claim and expense details|
|Basic Flow 1| press waiting list|
2| show all submitted claim for approval purpose with details(name, date, destination,claim status,total currency,approver name) sorted by start date of the travel |
3| choose one claim |
4| show all information about this claim in most details|
5| also show list of expense items below |
Exception||
|Test Cases|ApproveViewTest #1, ApproveViewTest #2, ApproveViewTest #3, ApproveViewTest #4|
|User Stories|US08.01.01, US08.02.01, US08.03.01|

## ApproverViewReceipt
|Use Case 17||
|----:|-----|
|Name | ApproverViewReceipt |
|Actor | Approver |
|Goal | see each expense item details and Receipt | 
|Trigger | press one expense item | 
Precondition | this expense is valid | 
Postcondition | view receipt |
Basic Flow 1| press one expense item |
2| show all detail of this expense item in new view with Receipt |
3| press return, go back to expense item list |
Exception 2| if no receipt, show no receipt mark | 
|Test Cases|ReceiptViewTest #1 |
|User Stories|US08.04.01, US08.05.01 |

## ApproverCommentsClaim
|Use Case 18||
|----:|-----|
|Name | ApproverCommentsClaim |
|Actor | Approver |
|Goal | add comments before approve or reject | 
|Trigger | enter one claim ready to approve or return | 
Precondition | all information is valid | 
Postcondition | return or approve claim with comments written by approver |
Basic Flow 1| press one claim|
2| add comments at bottom text field|
3| click return or approve |
4| change claim status |
Exception 3.1| if choose return, comment cannot be null |
3.2| cannot return or approve the claim which has been approved |
3.3| if claim status was returned or approved, cannot approve or return |
|Test Cases|ApproveCheckTest #1, ApproveCheckTest #2|
|User Stories|US08.06.01, US08.07.01, US08.08.01|

## UserAddDestination
|Use Case 19||
|----:|-----|
|Name | UserAddDestination |
|Actor | User |
|Goal | Add a destination to a claim | 
|Trigger | Press add destination button in edit claim screen | 
Precondition | User has a destination to add | 
Postcondition | Destination was added to claima and displayed in destination list |
Basic Flow 1| Press add destination button|
2| Enter destination name|
3| Enter reason for destination |
4| Return to edit claim screen|
|Test Cases|DestinationTest#1 and 2|
|User Stories|US01.02.01|

## UserAddDestinationGeoLocation
|Use Case 20||
|----:|-----|
|Name | UserAddDestinationGeoLocation |
|Actor | User |
|Goal | Add a geolocation to a destination | 
|Trigger | Choose add geolocation | 
Precondition | User has GPS or knows where the geolocation is on a map | 
Postcondition | Geolocation is added to destination |
Basic Flow 1| Press add geolocation|
2| Choose GPS or Map|
3| If GPS then return to claim screen|
4| Else Map , go to map screen|
Exception 2.1| No GPS or internet unavailable|
2.2| Notify user with message|
|Test Cases|GeoLocationControllerTest#4|
|User Stories|US10.02.01,US01.07.01|

## UserAddExpenseGeoLocation
|Use Case 21||
|----:|-----|
|Name | UserAddExpenseGeoLocation |
|Actor | User |
|Goal | Add a geolocation to a expense | 
|Trigger | Choose add geolocation | 
Precondition | User has GPS or knows where the geolocation is on a map | 
Postcondition | Geolocation is added to expense |
Basic Flow 1| Press add geolocation|
2| Choose GPS or Map|
3| If GPS then return to claim screen|
4| Else Map , go to map screen|
Exception 2.1| No GPS or internet unavailable|
2.2| Notify user with message|
|Test Cases|GeoLocationControllerTest#4|
|User Stories|US10.02.01,US04.09.01|

## UserSetHomeGeoLocation
|Use Case 22||
|----:|-----|
|Name | UserSetHomeGeoLocation |
|Actor | User |
|Goal | Set the home geolocation for the app | 
|Trigger | Choose set home geolocation | 
Precondition | User has a home geolocation they want to set | 
Postcondition | User's home geolocation is saved|
Basic Flow 1| Press set home geolocation|
2| Choose GPS or Map|
3| If GPS then return to claim screen|
4| Else Map , go to map screen|
Exception 2.1| No GPS or internet unavailable|
2.2| Notify user with message|
|Test Cases|GeoLocationControllerTest#2|
|User Stories|US10.02.01,US10.01.01|

## UserViewsGeoLocations
|Use Case 23||
|----:|-----|
|Name | UserViewsGeoLocation(s) |
|Actor | User |
|Goal | View a geolocation on map| 
|Trigger | Press geolocation icon | 
Precondition | User has internet connection and geolocations to view | 
Postcondition | System displays geolocations on map|
Basic Flow 1| Press geolocation|
2| System displays geolocations on map|
Exception 2.1| Internet unavailable|
2.2| Notify user with message|
|Test Cases|EditClaimActivityUITest#3,CreateUserActivityTest#8|
|User Stories|US10.03.01|

