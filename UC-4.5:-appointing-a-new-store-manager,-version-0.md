# Use cases: seller store owner.

## UC 4.5: appointing a new store manager. 

### Description: 
A store owner can appoint a registered user (that is not yet a store owner or a store manager), to be another manager of his store. The appointed store manager has only one appointee, who is one of the store’s owners. A starting store manager has only viewing permissions.

### Actor: 
User.

### Pre-conditions:
The User is a seller store owner in the system.

### Parameters: 
None.

### Post-conditions:
1\. The registered user that the User appointed, is one of the store’s managers.

2\. The chosen user’s (the new manager) permissions are only viewing permissions.

### Actions:

1\. The User chooses to appoint a new manager to his store.

2\. The User chooses which user he wants to appoint as a manager of his store.

3\. If the chosen user is not registered or is already one of the store’s owners or managers:

1. The system returns an error message to the User. 

4\. Else:

1. The system adds the new manager (the chosen user) as one of the store’s managers.

2. The system adds the store as one of the new manager’s (the chosen user’s) managed stores.

3. The system sets the new manager’s (the user’s) appointee to be the User.

4. The system sets the new manager’s (the user’s) permissions to be only viewing permissions.

5. The system returns a confirmation message to the User. 

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-27 03-19-03](https://user-images.githubusercontent.com/37842801/77708691-d330d280-6fd9-11ea-9f67-383e2bea7c61.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77708870-59e5af80-6fda-11ea-8c8e-59472eb30fa0.jpg)
