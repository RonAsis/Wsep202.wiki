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
selectedOption.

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
![uc5 1](https://user-images.githubusercontent.com/37290904/77804444-92e05b80-7090-11ea-9330-c19cc87b3d80.jpg)

### System sequence diagram:
![5 1](https://user-images.githubusercontent.com/37290904/77805781-d1c3e080-7093-11ea-9350-2b0988edaa22.png)
