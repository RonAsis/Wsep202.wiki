# Use cases: seller store owner.

## UC 4.6: Setting and editing the management options for an appointed manager.

### Description: 
A store owner can set and edit the management options for his appointed managers.

Each store manager can have his own management options.

### Actor:
User, Manager.

### Pre-conditions:
The User is a seller store owner in the system.

### Parameters: 
1\. The owner.

2\. The Manager.

3\. The permission.

### Post-conditions:

The management options of the user (manager) that the User appointed have been set\\ edited.

### Actions:

1\. The User chooses to set/edit the management options for an appointed manager.

2\. The User chooses which user he wants to edit/set the management options of.

3\. If the chosen user wasn’t appointed as store manager by the User: 

1. The system returns an error message to the User. 

4\. Else:

1. The User chooses the management option that he wants to edit/set.

2. The User enters the new management option.

3. The system changes the management option of the chosen user.

4. If there was a problem changing the management option of the chosen user:

   1. The system returns an error message to the User. 

5. Else:

   1. The system returns a confirmation message to the User. 

### Acceptance Tests:
[UC 4.6: Setting and editing the management options for an appointed manager, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.6:-Setting-and-editing-the-management-options-for-an-appointed-manager,-acceptance-tests)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77709518-6539da80-6fdc-11ea-9bb3-e7859a480c3d.jpg)
