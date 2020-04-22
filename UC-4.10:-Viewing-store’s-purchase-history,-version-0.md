# Use cases: seller store owner.

## UC 4.10: Viewing store’s purchase history.

### Description:
A store owner can view his store’s purchase history.

### Actor:
User, Store.

### Pre-conditions:
The User is a seller store owner in the system.

### Parameters:
1\. The owner.

2\. The store.

### Post-conditions:
The store’s purchase history doesn’t change.

### Actions:

1\. The User chooses to view his store’s purchase history.

2\. The system gets all of the receipt the are connected to store.

3\. The system returns all of the receipt the are connected to store (the store’s purchase history) to the User. 

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-27 04-40-04](https://user-images.githubusercontent.com/37842801/77712535-1b092700-6fe5-11ea-9c9d-8be929f88f15.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77712670-83580880-6fe5-11ea-8e68-459a53a46670.jpg)
