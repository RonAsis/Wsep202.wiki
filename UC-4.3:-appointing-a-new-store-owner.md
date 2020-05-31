# Use cases: seller store owner.

## UC 4.3: appointing a new store owner. 

### Description: 

A store owner can appoint a registered user (that is not yet a store owner), to be another owner of his store. The appointed store owner has the same rights as his appointee.

### Actor:
 
User.

### Pre-conditions:

The User is a seller store owner in the system.

### Parameters: 

1\. The owner.

2\. The store.

3\. The new owner.

4\. The owner's UUID.

### Post-conditions:

If all of the store's owners approved the appointing of the new owner:

1\. The user that the User appointed, is one of the store’s owners.

2\. The appointed store owner has the same rights as his appointee.

Else

1\.  The user that the User appointed, is not one of the store’s owners.

### Actions:

1\. The User chooses a user to appoint as an owner to his store.

2\. If the chosen user is not registered or is already a one of the store’s owners

1. The system returns an error message to the User. 

3\. Else:

1. The system creates a new appointing agreement for the new owner.

2. The system sends a notification to all of the store's owners, asking them whether or not they approve the appointing of the new owner.

3. If all of the owners approve the appointing:

   1. The system adds the new owner (the chosen user) as one of the store’s owners.

   2. The system adds the store as one of the new owner’s (the chosen user’s) owned stores.

   3. The system sets the new owner’s (the user’s) appointee to be the User.

   4. The system returns a confirmation message to the User. 

4. Else:

   1. The system doesn't add the new owner as one of the store's owners.

   2. The system returns an error message to the the User.

### Acceptance Tests:
[UC 4.3: appointing a new store owner, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.3:-appointing-a-new-store-owner,-acceptance-tests)

### System sequence diagram:
![a (1)](https://user-images.githubusercontent.com/37842801/77710597-8d770880-6fdf-11ea-8c25-9152e7344840.jpg)

