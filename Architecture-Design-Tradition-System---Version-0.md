# General
In this documentation we go to present the Architecture Design of Trading System.

![image](https://user-images.githubusercontent.com/37269047/84199726-511b5a80-aaae-11ea-91af-bb35d6c0630b.png)

The Architecture divide into 6 Layers:

## Data Layer 

## Data Base

## Pretension Layer 
The interface API of the user with the system

## Communication Layer 
enable to Pretension Layer communication with the server
### Controllers
for each service we create controller for communication with this service.

## Service Layer 
This layer is use for to get service from the Server.

### User Service 
This is the only one component in the service Layer. it's will include of services of all the optional users. 

### Guest Service 
the rule of this service its to take care with all the operations that the Guest can do:
* Registration.
* Login.
* Watch on stores data and product data.
* Search products by filters.
* Save product in the shopping cart.  
* Watch on the shopping cart and edit its.
* Purchase products.

### Buyer Registration Service
the rule of this service its to take care with all the operations that the Buyer Registration can do:
* **All what the Guest can do without login and Registration.**
* Logout.
* Review writing on Products purchased by them.
* Rate Products and store purchased by them.
* Send questions to store.
* File a complaint to the administrators.
* View the history of the purchases
* Watch and edit personal data.

### Store Owner Service
the rule of this service its to take care with all the operations that the Trading Administrator can do:
* Manages the store's product inventory.
* Define and edit the possible types of purchase and discount in store, and purchase and discount policy.
* Subscribe a registered user to store owner.
* remove registered user from store owner.
* Subscribe a registered user to manager store.
* Limit the capabilities of the store manager he subscribed.
* remove registered user from manager store.
* close store.
* answer on user questions.
* View the history of the purchases in his store.
* The first open store can define constraints to the store policy.

### Seller Store Manager
the rule of this service its to take care with all the operations that the Seller Store Manager can do:
* according by the constraints defined the owner store.

### Trading Administrator Service
the rule of this service its to take care with all the operations that the Trading Administrator can do:
* close store forever.
* remove Buyer Registration Service.
* Watch and response to user complaints.
* View the history of the purchases of buyers and stores.
* Watch data of system management.

## Domain Layer
In this Layer you can found all the functional of the server.

This Layer divide into 1 component parts:
* Trading System Management

### Trading System Management
This is the manager of the system.
* Most of the operation of the manager Trading Administrator Are done through this.
* Its the center of the system.
* All purchases are managed from here.
* its responsible for manage all requests and responses from external systems.
* registration to system.
* remove user

External Systems
### Security 
This is responsible for security of secret details of the user:
* Encrypt the password.
* Card details.

### Charge System
This is responsible to charge the user card.

### Supply System
This is responsible on the supply of the system

## Facades
The purpose of these is to enable communication with components. 
Its use as API to the components. 

### The Facades
* **TradingSystemFacade** - Used to allow communication with the component TradingSystemManagement.
* **ServiceFacade** - Used to allow send notification from the server to the client, the domain create communication with service with the ServiceFacade.