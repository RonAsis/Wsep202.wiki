# General
In this We go to present the Architecture Design of Tradition System of all the System.

![Architecture Diagram - Trading System](https://user-images.githubusercontent.com/37269047/76768855-4baabe80-67a4-11ea-9852-411058b6c3e0.jpg)

The Architecture divide into five Layers:
## Pretension Layer
include the GUI of the system and the controller.
## Service Layer 
the controllers talks with this layer in-order to get service from the Server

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

### Store Owner Manager Service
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
