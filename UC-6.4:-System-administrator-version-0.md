# System administrator

## UC 6.4:  view store and buyer's purchase history.

### Description: 
Administrator can view store and buyer's purchase history.

### Actors:
User, Trading system.

### Pre-conditions:
1. The user is an Administrator in the system.

### Post-conditions:
The store and buyer's purchase history don't change.

### Parameters:
user: User <br>
Or <br>
store: Store.

### Actions:
1\. The system presents 2 options: “view buyer purchase history that performed in all stores” or “view store  
    purchase history from all buyers”.

2\. If the User selects “view buyer purchase history that performed in all stores”:

1. The User selects buyer (**user: User**).

2. The system check if **user** exists:

3. If **user** exists:

   * The system gets all of **user** purchase history that performed in all stores (that are connected to **user**).

   * The system returns all of **user** purchase history that performed in all stores (that are connected to **user**).

4. Else:

   * The system presents an error message accordingly.

3\. If the User selects “view store purchase history from all buyers”:	

1. The User selects store (**store: Store**).

2. The system check if **store** exists:

3. If **store** exists: 

   * The system gets all of **store** purchase history from all buyers (that are connected to **store**).

   * The system returns all of **store** purchase history from all buyers (that are connected to **store**).

4\. Else:

   1. The system returns an error message accordingly.

### Acceptance Tests Ucs (positive and negative):
![uc6 4](https://user-images.githubusercontent.com/37290904/77230819-ac206e00-6b9f-11ea-81dc-74947b71399f.jpg)

### System sequence diagram:
![plantuml (5)](https://user-images.githubusercontent.com/37290904/77372122-a1b3cf00-6d6d-11ea-9209-c256d3d94693.png)