# Seller Store Manager

## UC 5.1: Managing a store

### Description:  
May perform store management operations in accordance with the permissions granted to him by the store owner who
appointed him.

### Actors: 
User.

### Pre-conditions:
1. The user is a SellerStoreManager in the system.

### Parameters:
userName, storeId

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
![Screenshot from 2020-05-02 15-52-12](https://user-images.githubusercontent.com/37290904/80864697-f4e24100-8c8c-11ea-88a6-a5f2697a4f2f.png)

### System sequence diagram:
![5 1](https://user-images.githubusercontent.com/37290904/77805781-d1c3e080-7093-11ea-9350-2b0988edaa22.png)
