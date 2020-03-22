# Use cases: seller store owner.

## UC 4.6: Setting and editing the management options for an appointed manager.

### Description: 
A store owner can set and edit the management options for
his appointed managers.

Each store manager can have his own management options.

### Actor:
SellerStoreOwner.

### Pre-conditions:

1\. The system started up successfully.

2\. The current user is logged to the system as a SellerStoreOwner.

3\. The SellerStoreOwner chose to set\\ edit the management options for
an appointed manager.

### Parameters: 
None.

### Post-conditions:

The management options of the manager that the owner appointed have been
set\\ edited.

### Actions:

1\. The owner chooses which user he wants to edit\\ set the management
options of.

2\. If the chosen user wasn’t appointed as store manager by the owner:

1. The system displays an error message on screen.

3\. Else:
1. The owner chooses the management option that he wants to edit\\ set.\
2. The owner enters the new management option.

3. The system changes the management option of the chosen user.

4. If there was a problem changing the management option of the user:\
   1. The system displays an error message on screen.

5. Else:

   1. The system displays a confirmation message on screen.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-22 01-00-18](https://user-images.githubusercontent.com/37842801/77238462-de9a8d00-6bd8-11ea-894f-66c9810bf47c.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77238486-130e4900-6bd9-11ea-9c84-8108a16036f1.png)
 