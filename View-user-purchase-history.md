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

1. The User selects “view user purchase history”:

2. The system check if user exists:

3. If user exists:

   1. The system gets all of the receipts that are connected to this userName.

   2. The system returns all of user purchase history(=receipts) that performed by this user (that is connected to userName).

4. Else:

   1. The system returns an error message accordingly.


### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-05-02 16-04-53](https://user-images.githubusercontent.com/37290904/80864938-b2b9ff00-8c8e-11ea-9285-d43a20c1ec29.png)

### System sequence diagram:
![plantuml (2)](https://user-images.githubusercontent.com/37290904/80273093-14e79280-86d8-11ea-97d6-1ad9291df6a6.png)
