# Seller Store Manager

## UC 5.1: Seller Store Manager

### Description:  
May perform store management operations in
accordance with the permissions granted to him by the store owner who
appointed him.

### Actors: 
SellerStoreManager, Trading system.

### Pre-conditions:
The current user logged to the system as a SellerStoreManager.

### Parameters:
None.

### Post-conditions:
1. The store's purchase history doesn't change.
2. The store's users\' queries don\'t change.

### Actions:
1. The system presents all the possible options for the action of
SellerStoreManager.
2. The SellerStoreManager selects one of the given options.\
3. If the system check shows that the SellerStoreManager has permission
to do this action:  <br>
             1. The system presents a confirmation message accordingly.
4. Else:  <br>
             1. The system presents an error message accordingly.

### Acceptance Tests Ucs (positive and negative):
![uc5 1](https://user-images.githubusercontent.com/37290904/77230643-53040a80-6b9e-11ea-85ef-b8ec8aa3a3f0.jpg)

### System sequence diagram:
![plantuml (4)](https://user-images.githubusercontent.com/37290904/77371246-8b0c7880-6d6b-11ea-947d-b99c224ac4f4.png)
