# Guest Buyer use case

## UC 2.4: Guest information watch

### UC 2.4.1: Guest watch on stores information

### Description: A Guest can watch on information of stores.

### Actors: Guest.

### Precondition:
1. There are stores in the Trading system.

### Postconditions:
1. The information of the selected store is displayed by the system.

### Parameters: selectedStore - the store which the user selected to watch over its information.

### Action:
1. The Guest ask to watch on stores information.
2. The system ask the user to select a store to watch on it's details from a list of all stores.
3. The user enter the requested selectedStore.
4. The system validates the inserted selectedStore.
5. If the selectedStore is exist:
   1. The system displays selectedStores's information.
6. If the selectedStore is not exist in the system:
   1. The system indicates that the the proccess for watching of selectedStore's information failed.

![](![AT2 4 1](https://user-images.githubusercontent.com/37221013/77329498-b91b9980-6d26-11ea-934d-cf93671dccb9.png))

### System sequence diagram:

