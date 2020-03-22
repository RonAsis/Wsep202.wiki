# Use cases: seller store owner.

## UC 4.5: appointing a new store manager. 

### Description: 
A store owner can appoint a registered user (that is not
yet a store owner or a store manager), to be another manager of his
store. The appointed store manager has only one appointee, who is one of
the store’s owners. A starting store manager has only viewing
permissions.

### Actor: 
SellerStoreOwner.

### Pre-conditions:

1\. The system started up successfully.

2\. The current user is logged to the system as a SellerStoreOwner.

3\. The SellerStoreOwner chose to appoint a new manager to his store.

### Parameters: 
None.

### Post-conditions:

The registered user that the store owner appointed, is one of the
store’s managers.

### Actions:

1\. The owner chooses which user he wants to appoint as a manager of his
store.

2\. If the chosen user is not registered or is already a store owner or
is already a store manager:

1. The system displays an error message on screen.

3\. Else:

1. The system changes the chosen user’s type to be “manager”.

2. The system sets the new manager’s (the user’s) permissions to be only
viewing permissions.

3. The system sets the new manager’s (the user’s) appointee to be the
owner.

4. The system adds the user (new manager) as one of the owner’s
appointed managers.

5. The system displays a confirmation message on screen.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-22 00-51-57](https://user-images.githubusercontent.com/37842801/77238319-b8282200-6bd7-11ea-9dad-0d3d112b4ff3.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77238370-f9b8cd00-6bd7-11ea-9a5c-c1f7d3619eaf.jpg)
