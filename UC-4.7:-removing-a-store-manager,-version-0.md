# Use cases: seller store owner.

## UC 4.7: removing a store manager. 

### Description: 
A store owner can remove the managers that he appointed.

### Actor:
User.

### Pre-conditions:
The User is a seller store owner in the system.

### Parameters:
None.

### Post-conditions:
The user/manager that the User chose, is no longer one of the store’s managers.

### Actions:

1\. The User chooses to remove a manager from his store.

2\. The User chooses which user he wants to he wants to remove as a manager from his store.

3\. If the chosen user wasn’t appointed as store manager by the User: 

1. The system returns an error message to the User. 

4\. Else:

1. The system removes the chosen user from being one of the store’s appointed managers. 

2. The system removes the store from being one of the store’s that the chosen user manages.

3. The system returns a confirmation message to the User. 

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-27 04-16-27](https://user-images.githubusercontent.com/37842801/77711348-c9ab6880-6fe1-11ea-8130-5dba43869d37.png)

### System sequence diagram:
![c](https://user-images.githubusercontent.com/37842801/77713039-6cfe7c80-6fe6-11ea-937a-fa44fe51e09d.jpg)
