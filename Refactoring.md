### Refactoring Documentation:

**ClaimListController:**  
March 27th 2015 

In the ClaimListController there were many instances where a new anonymous listener was created for  listening to updates to the model classes and then saving the claimlist to file/server. Because all the listeners have the same functionality adding a ClaimListSaveListener class to the project reduced the amount of redundant code in ClaimListController and gets used in the GeoLocationController also.

**FileManager:**  
April 4th 2015 

In the ClaimListController there were many instances where a new anonymous listener was created for  listening to updates to the model classes and then saving the claimlist to file/server. Because all the listeners have the same functionality adding a ClaimListSaveListener class to the project reduced the amount of redundant code in ClaimListController and gets used in the GeoLocationController also.