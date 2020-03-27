# Seller Store Manager

## UC 5.1: Seller Store Manager

### Description:  
May perform store management operations in accordance with the permissions granted to him by the store owner who
appointed him.

### Actors: 
User.

### Pre-conditions:
1. The user is a SellerStoreManager in the system.

### Parameters:
None.

### Post-conditions:
1. The store's purchase history doesn't change.
2. The store's users' queries don't change.

### Actions:
1\. The system presents all the possible options for the action of the User.

2\. The User selects one of the given options.

3\. The system check if the User has permission to do this action.

4\. If the system check shows that there is a permission:

   1. The system returns a confirmation message accordingly.

5\. Else:

   1. The system returns an error message accordingly.

### Acceptance Tests Ucs (positive and negative):
![uc5 1](![5 1](![uc5 1](https://user-images.githubusercontent.com/37290904/77807328-8a8c1e80-7098-11ea-84d5-1764fa6df6b9.jpg)

### System sequence diagram:
![5 1](https://user-images.githubusercontent.com/37290904/77805781-d1c3e080-7093-11ea-9350-2b0988edaa22.png)
