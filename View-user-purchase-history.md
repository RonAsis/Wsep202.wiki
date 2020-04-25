# System administrator

## UC 6.4:  view user purchase history.

### Description: 
Administrator can view user purchase history.

### Actors:
User.

### Pre-conditions:
1. The user is an Administrator in the system.

### Post-conditions:
The store purchase history don't change.

### Parameters:
administratorUsername, userName.

### Actions:

1\. The User selects “view user purchase history”:

2. The system check if user exists:

3. If user exists:

   1. The system gets all of the receipts that are connected to this userName.

   2. The system returns all of user purchase history(=receipts) that performed by this user (that is connected to userName).

4. Else:

   1. The system returns an error message accordingly.


### Acceptance Tests Ucs (positive and negative):
![uc6 4](https://user-images.githubusercontent.com/37290904/77807446-e5be1100-7098-11ea-9c84-862bc1845b1e.jpg)

### System sequence diagram:
![plantuml (2)](https://user-images.githubusercontent.com/37290904/80273093-14e79280-86d8-11ea-97d6-1ad9291df6a6.png)
