### Refactoring Documentation:

**ClaimListController:**  
March 27th 2015 

In the ClaimListController there were many instances where a new anonymous listener was created for  listening to updates to the model classes and then saving the claimlist to file/server. Because all the listeners have the same functionality adding a ClaimListSaveListener class to the project reduced the amount of redundant code in ClaimListController and gets used in the GeoLocationController also.

April 4th 2015

Instead having a addExpense and removeExpense function in the ClaimListController, those functions were moved to the ExpenseListController. 

**FileManager:**  
April 4th 2015 

File Manager was looked at and it was decided that spliting it into 3 sepeate FileManages for User, ClaimList, and Submitted ClaimList only lead to more code and code that required more knowledge elsewhere to handle. So parseResponse was made into it's own class and took three methods out of FileManger.

**SearchHit:**  
April 4th 2015 

All non-essential code was deleted for this class, including it's neighboring class 'hits' and 'searchResponse'. Only the generalization of source was need.

**User: Password Hashing**  
April 4th 2015 

A public method was added to User that takes a string and hashes it into a SHA-256 bit byte array. It was placed in User since all hashing done in the app is associated with comparing passwords in User. This removed repititious code in the app and in test cases.

**ClaimListAdaptor**

April 4th 2015

Moved the function getAmountTotals() form ClaimListAdaptor to ExpenseListController. Reduced the amount of code in the adaptor and allows us to resuse the getAmountTotals() function in the ApproverClaimListAdaptor

**General**

We ran eclipse's JDeoderant BadSmells plugin on our code, however decided that none of the suggested refactoring was helpful. Also we solved most of the eclipse warnings.