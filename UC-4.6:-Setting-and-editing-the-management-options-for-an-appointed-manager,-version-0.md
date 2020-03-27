# Use cases: seller store owner.

## UC 4.6: Setting and editing the management options for an appointed manager.

### Description: 
A store owner can set and edit the management options for his appointed managers.

Each store manager can have his own management options.

### Actor:
SellerStoreOwner.

### Pre-conditions:
The User is a seller store owner in the system.

### Parameters: 
None.

### Post-conditions:

The management options of the user (manager) that the User appointed have been set\\ edited.

### Actions:

1\. The User chooses to set/edit the management options for an appointed manager.

2\. The User chooses which user he wants to edit/set the management options of.

3\. If the chosen user wasn’t appointed as store manager by the User: 

1. The system returns an error message to the User. 

4\. Else:

1. The User chooses the management option that he wants to edit/set.

2. The User enters the new management option.

3. The system changes the management option of the chosen user.

4. If there was a problem changing the management option of the chosen user:

   1. The system returns an error message to the User. 

5. Else:

   1. The system returns a confirmation message to the User. 

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-27 03-28-46](https://user-images.githubusercontent.com/37842801/77709141-2a837280-6fdb-11ea-8db9-0e65c9e12276.png)

### System sequence diagram:
![a (1)](https://user-images.githubusercontent.com/37842801/77709360-daf17680-6fdb-11ea-9db0-d9935437cff6.jpg)
