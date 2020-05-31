# Use cases: seller store owner.

## UC 4.4: removing a store owner. 

### Description: 
A store owner may remove a previously appointed store owner's.
Removing a store owner will result in the removal of all appointed owners and managers who were appointed by him.

### Actor:
User.

### Pre-conditions:
1\.The store exists in system.

2\.The User & the owner that needs to be removed are owners of the store.

### Parameters:

1\. The store.

2\. The owner(/User).

3\. The removedOwner.

4\. The owner's UUID.

### Post-conditions:
The user/removedOwner that the User/owner chose, is no longer one of the store’s owners and all of the owners & managers appointed by him are removed.

### Actions:

1\. The User chooses to remove a certain owner from his store.

2\. If the chosen user wasn’t appointed as store owner by the User: 

1. The system returns an error message to the User. 

3\. Else:

1. The system removes the chosen user from being one of the store’s owners. 

2. The system removes the store from being one of the store’s that the chosen user owns.

3. The system removes all owners and managers that were appointed by the removed owner.

4. The system removes the store from being one of the store’s that the removed owners and managers own\manage.

3. The system returns a confirmation message to the User. 

### Acceptance Tests:
[UC 4.4: removing a store owner, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.4:-removing-a-store-owner,-acceptance-tests)

### System sequence diagram:
![c](https://plantuml-server.kkeisuke.app/png/PP1D2iD028NtSmfNfONq0bcKRBekzES0DcDBO6O4DGczVMUIG4EpKT7lFSL63SNw61psngcFJnA7hR70GtDP0XnFSFkeKQn1AF90bp6HxBd42gPqv-iqgK2pbWx5enlGQ54w33QJCA8kDjxDm-q2m10W4NdoiqfX1n4JldEvKfNpQcWvlLWYMiS98gbcp55G0X9XsV3dqls1oJjF__UkEjCZcepbDtq1.png)
