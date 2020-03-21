# System administrator

## UC 6.4:  view store and buyer\'s purchase history.

### Description: 
Administrator can view store and buyer\'s purchase history.

### Actors:
Administrator.

### Pre-conditions:
The current user logged to the system as an Administrator.

### Post-conditions:
The store and buyer\'s purchase history don\'t change.

### Parameters:
User name: Israel
Or
Store name: store1

Actions:
1. The system presents [2]{dir="rtl"} options: "view buyer purchase
history that performed in all stores" or "view store purchase history from all buyers".
2. If the Administrator selects "view buyer purchase history that
performed in all stores":  <br>
          1. The Administrator selects buyer with user-name: \"Israel\".  <br>
          2. If the system check shows that buyer with user-name: \"Israel\" exists:  <br><br><br>
                      &emsp 1. The system gets (from the database) all of the buyer purchase history that performed in all 
                         stores, which connected to user-name: \"Israel\".  <br><br><br>
                      &emsp 2. The system presents all of the buyer purchase history that performed in all stores, which 
                         connected to user-name: \"Israel\".
          3. Else:  <br><br><br>
                      1. The system presents an error message accordingly.
3. If the Administrator selects "view store purchase history from all buyers":  <br>
          1. The Administrator selects store with store-name: \"store1\".  <br>
          2. If the system check shows that store with store-name: \"store1\" exists:  <br>
                      1. The system gets (from the database) all of the store purchase history from all buyers, which 
                         connected to store-name: \"store1\".  <br>
                      2. The system presents all of the store purchase history from all buyers, which connected to store- 
                         name: \"store1\".  <br>
          3. Else:  <br>
                      1. The system presents an error message accordingly.

### Acceptance Tests Ucs (positive and negative):
![uc6 4](https://user-images.githubusercontent.com/37290904/77230819-ac206e00-6b9f-11ea-81dc-74947b71399f.jpg)

### System sequence diagram:
![6 4](https://user-images.githubusercontent.com/37290904/77230823-bb9fb700-6b9f-11ea-97d5-40b758599c63.png)

