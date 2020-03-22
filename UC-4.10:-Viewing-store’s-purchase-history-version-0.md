# Use cases: seller store owner.

## UC 4.10: Viewing store’s purchase history.

### Description:

A store owner can view his store’s purchase history.

### Actor:

SellerStoreOwner.

### Pre-conditions:

1\. The system started up successfully.

2\. The current user is logged to the system as a SellerStoreOwner.

3\. The SellerStoreOwner chose to view his store’s purchase history.

### Parameters:

None.

### Post-conditions:

The store’s purchase history doesn’t change.

### Actions:

1\. The system gets all of the receipt the are connected to store.

2\. The system displays all of the receipt the are connected to store
(the store’s purchase history) on the screen.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-22 01-18-26](https://user-images.githubusercontent.com/37842801/77238729-97fa6200-6bdb-11ea-9987-48f685af97cc.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77238733-a0eb3380-6bdb-11ea-9aef-99fc1e5654f9.png)
