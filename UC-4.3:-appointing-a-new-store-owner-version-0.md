# Use cases: seller store owner.

## UC 4.3: appointing a new store owner. 

### Description: 
A store owner can appoint a registered user (that is not
yet a store owner), to be another owner of his store. The appointed
store owner has the same rights as his appointee.

### Actor: 
SellerStoreOwner.

### Pre-conditions:

1\. The system started up successfully.

2\. The current user is logged to the system as a SellerStoreOwner.

3\. The SellerStoreOwner chose to appoint another owner to his store.

### Parameters: 
None.

### Post-conditions:

The registered user that the store owner appointed, is one of the
store’s owners.

### Actions:

1\. The owner chooses which user he wants to appoint as an owner of his
store.

2\. If the chosen user is not registered or is already a store owner

1. The system displays an error message on screen.

3\. Else:

1. The system changes the chosen user’s type to be “owner”.

2. The system sets the new owner’s (the user’s) rights to be as those of
a store’s owner.

3. The system sets the new owner’s (the user’s) appointee to be the
owner.

4. The system adds the user (new owner) as one of the owner’s appointed
owners.

5. The system sets the user as one of the store’s owners.

6. The system displays a confirmation message on screen.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-22 00-47-11](https://user-images.githubusercontent.com/37842801/77238189-c6297300-6bd6-11ea-862d-4acada19a453.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77238242-30daae80-6bd7-11ea-88e4-df1ac213c8ed.jpg)