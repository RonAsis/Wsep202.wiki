# Use cases: System administrator

## UC 6.5: Can view system behavior information.

### Description: 
1. The administrator can view the number of daily visitors to the system, across populations: guests, non-admin users or store owners, non-store owner managers, store owners and administrators. 

### Actors:
User.

### Pre-conditions:
1. The user is an Administrator in the system.

### Post-conditions:
info about the system dispalyed.

### Parameters:
administratorUsername.

### Actions:

1. The User selects “view store purchase history”:

2. The system check if store exists:

3. If store exists:

   1. The system gets all of the receipts that are connected to this storeId.

   2. The system returns all of store purchase history(=receipts) that performed in store (that is connected to storeId).

4. Else:

   1. The system returns an error message accordingly.


### Acceptance Tests:
[UC 6.4.1: viewing store purchase history, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-6.4.1:-viewing-store-purchase-history,-acceptance-tests)

### System sequence diagram:
![plantuml (3)](https://user-images.githubusercontent.com/37290904/80273317-dc48b880-86d9-11ea-931c-0f61532c3125.png)
