# Use cases: seller store owner.

## UC 4.5: appointing a new store manager. 

### Description: 
A store owner can appoint a registered user (that is not yet a store owner or a store manager), to be another manager of his store. The appointed store manager has only one appointee, who is one of the store’s owners. A starting store manager has only viewing permissions.

### Actor: 
User.

### Pre-conditions:
1. The User is a seller store owner in the system.
2. The new manager needs to be registered in system.

### Parameters: 

1\. The store.

2\. Store owner.

3\. Store manager.

### Post-conditions:
1\. The registered user that the User appointed, is one of the store’s managers.

2\. The chosen user’s (the new manager) permissions are only viewing permissions.

### Actions:

1\.  The User chooses a user to appoint as a manager to his store.

2\. If the chosen user is not registered or is already one of the store’s owners or managers:

1. The system returns an error message to the User. 

3\. Else:

1. The system adds the new manager (the chosen user) as one of the store’s managers.

2. The system adds the store as one of the new manager’s (the chosen user’s) managed stores.

3. The system sets the new manager’s (the user’s) appointee to be the User.

4. The system sets the new manager’s (the user’s) permissions to be only viewing permissions.

5. The system returns a confirmation message to the User. 

### Acceptance Tests:
[UC 4.5: appointing a new store manager, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.5:-appointing-a-new-store-manager,-acceptance-tests)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77710818-1ee67a80-6fe0-11ea-9d0b-394982bc2989.jpg)
