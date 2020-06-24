# Use cases: seller store owner.

## UC 4.7: removing a store manager. 

### Description: 
A store owner can remove the managers that he appointed.

### Actor:
User.

### Pre-conditions:
1. The User is a seller store owner in the system.
2. Thee user that needs to be removed is a manager in the store.

### Parameters:

1\. The store

2\. The owner

3\. The manager

### Post-conditions:
The user/manager that the User chose, is no longer one of the store’s managers.

### Actions:

1\. The User chooses to remove a certain manager from his store.

2\. If the chosen user wasn’t appointed as store manager by the User: 

1. The system returns an error message to the User. 

3\. Else:

1. The system removes the chosen user from being one of the store’s appointed managers. 

2. The system removes the store from being one of the store’s that the chosen user manages.

3. The system returns a confirmation message to the User. 

### Acceptance Tests:
[UC 4.7: removing a store manager, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.7:-removing-a-store-manager,-acceptance-tests)

### System sequence diagram:
![c](https://user-images.githubusercontent.com/37842801/77713039-6cfe7c80-6fe6-11ea-937a-fa44fe51e09d.jpg)
