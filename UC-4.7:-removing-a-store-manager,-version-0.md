# Use cases: seller store owner.

## UC 4.7: removing a store manager. 

### Description: 
A store owner can remove the managers that he appointed.

### Actor:
SellerStoreOwner.

### Pre-conditions:

1\. The system started up successfully.

2\. The current user is logged to the system as a SellerStoreOwner.

3\. The SellerStoreOwner chose to remove a store manager.

### Parameters:
None.

### Post-conditions:

The manager that the owner chose, is no longer one of the store’s
managers.

### Actions:

1\. The owner chooses which user he wants to he wants to remove as a
manager from his store.

2\. If the chosen user wasn’t appointed as store manager by the owner:

1. The system displays an error message on screen.

3\. Else:

1. The system changes the chosen user’s type to be “buyer”.

2. The system sets the user’s appointee to be null.

3. The system removes the user from being one of the owner’s appointed
managers.

4. The system displays a confirmation message on screen.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-22 01-13-56](https://user-images.githubusercontent.com/37842801/77238614-806ea980-6bda-11ea-9d7d-89ab9b5cbdb5.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77238634-c0359100-6bda-11ea-9720-ebe5e71438cf.jpg)
