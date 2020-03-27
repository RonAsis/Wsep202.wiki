# Use cases: seller store owner.

## UC 4.3: appointing a new store owner. 

### Description: 
A store owner can appoint a registered user (that is not yet a store owner), to be another owner of his store. The appointed store owner has the same rights as his appointee.

### Actor: 
User.

### Pre-conditions:
The User is a seller store owner in the system.

### Parameters: 
None.

### Post-conditions:
1\. The user that the User appointed, is one of the store’s owners.

2\. The appointed store owner has the same rights as his appointee.

### Actions:

1\. The User chooses to appoint another owner to his store.

2\. The User chooses which user he wants to appoint as an owner of his store.

3\. If the chosen user is not registered or is already a one of the store’s owners

1. The system returns an error message to the User. 

4\. Else:

1. The system adds the new owner (the chosen user) as one of the store’s owners.

2. The system adds the store as one of the new owner’s (the chosen user’s) owned stores.

3. The system sets the new owner’s (the user’s) appointee to be the User.

4. The system returns a confirmation message to the User. 

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-27 03-03-19](https://user-images.githubusercontent.com/37842801/77707901-99f76300-6fd7-11ea-8fd8-17e6ea41517e.png)

### System sequence diagram:
![a (1)](https://user-images.githubusercontent.com/37842801/77710597-8d770880-6fdf-11ea-8c25-9152e7344840.jpg)

