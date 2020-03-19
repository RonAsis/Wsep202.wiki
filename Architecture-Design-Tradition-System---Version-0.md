# General
In this documentation we go to present the Architecture Design of Tradition System of all the System.

![Architecture Diagram - Trading System](https://user-images.githubusercontent.com/37269047/77092663-a9444280-6a12-11ea-9b90-59f1c8f3a065.jpg)
White class diagram which defines the relations and hierarchy between classes that covers the requirements.

The Architecture divide into Two Layers:

## Service Layer 
this layer in-order its use for to get service from the Server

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

## Business Logic Layer
All the complicated operations management system takes place here

This Layer divide into 3 main packages patrs:
* Trading system  kit
* User kit
* Store kit

### Trading system kit

### Trading System Management
This is the manager of the system.
* it responsible to pass notification for all the users according by the event.
* Most of the operation of the manager Trading Administrator Are done through this.
* Its the center of the system.
* All purchases are managed from here.

### Inquiry System
* All the user that want send inquiry to the Trading Administrator Are done through this.

### Eternal Service Management
* its responsible for manage all requests and responses from external systems.

### User kit

### User Management
This is the manager of all the operation that can do with the user:
* registration to system.
* Switch to another user type.
* remove user
* edit user details.
* reset password.

### User Security 
This is responsible for security of secret details of the user:
* Encrypt the password

### Store kit

### Store Management
This responsible of the management of all stores:
* open new store.
* close store.

### Policy Management
This responsible of the management of creation and update of store policy.

## Data Access Layer
all the daos of the system be here. the the rule of the daos is access to DB

## Data Layer
The DB of the system. There are some of entity in the system:
### Users 
its include all the details of the users in the system.

### products 
its include all the details of the products in the system.

### System History
its include all the details of the operations in the system.

### Stores History
its include all the details of the operations in the system.

## External System:
Supply System 
Charge System 
These is out system that can be replaced with other systems.
There is a two-way dependence between these:
1. That Trading system can send requests.
2. That Supply and Charge system can know the objects to be passed to there for calculation.
