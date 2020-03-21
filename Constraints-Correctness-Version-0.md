For each correctness constraint we’ll show how we will ensure its existence:
###  1.	At least one system administrator. Administrator must be registered (meaning he has been through registration process)

      a. scenario to check if there is a system administrator:

        1.  A guest enters to the trading system.
        2. The system checks if there is an administrator in the database.
        3. If there is an administrator in the database:
         3.1. Show the homepage.
        4. Else:
         4.1. Show an error message that explains that in order to enter to the trading system there must be at least one 
         system administrator in the database.

      Input: no input, the guest tries to enter the system.

      output: if there is an administrator, the system will show the homepage. Else an error message will be displayed. 

      b. As shown in the UserType* note, every user (except for the guest) must go through the registration process.   

###  2.	A store owner or store manager must be registered 
 As shown in the UserType* note, every user (except for the guest) must go through the registration process. In particular the owner of the store and the manager.  

###  3.	Integrity 
for example we will show scenario a:
	(I) Buyers cannot be charged for transactions that they didn’t make, nor (II) can they be charged a different amount than what they are supposed to be charged –  

     scenario (I)

	1. The buyer enters to the system.
	2. The buyer searches for the product that he wants.
	3. The buyer finds the product that costs x$ and adds it to the cart.
	4. The buyer clicks on the cart and clicks on ‘pay’.
	5. The buyer clicks ‘cancel’ or ‘exit’. 
        Input (before clicking pay): the product that the buyer chose (clicked on).
        Output: the system does not charge the buyer.

     scenario (II)

	1. The buyer enters to the system.
	2. The buyer searches for the product that he wants.
	3. The buyer finds the product that costs x$ and adds it to the cart.
	4. The buyer clicks on the cart and clicks on ‘pay’.
	5. The buyer inserts the necessary information, including credit card details. 
	6. The buyer ensures that the shown amount is x$ and clicks ‘confirm’.
        Input (after clicking pay): the buyer inserts his credit card details. 
        Output: the system will return a confirmation message that his credit card will be charged x$.
  
###  4.	An active (non-closed) store must have at least one owner 
as shown in the class diagram if there is a Store there must be a User who is its owner.  

###  5.	The buyer has a single shopping bag for each store. A buyer's shopping cart contains a collection of all his shopping bag
as shown in the class diagram the classes Store, User and ShoppingBag have a trinary relation of 1 to 1, for each Store and User there is only one shopping bag. 
In addition, the User’s shopping cart is represented as a list of shopping bags in the User class. This constraint is automatically enforced by the programming language. 

###  6.	Buyer's shopping cart (guest or registered) is his exclusive property and is not alterable by any other user
as we said in the previous constraint (constraint number 5), the shopping cart is represented as a list of shopping bags in the User class. For that reason, no user can change another user’s shopping cart. 

###  7.	There needs to be at least one connection to the charging system 
as shown in the class diagram the class TradingSystemManagement holds a 1 to 1 connection to ExternalServiceManagement class. The ExternalServiceManagement holds a 1 to 1 connection to the ChargeSystem. 

###  8.	There needs to be at least one connection to the suppling system
as shown in the class diagram the class TradingSystemManagement holds a 1 to 1 connection to ExternalServiceManagement class. The ExternalServiceManagement holds a 1 to 1 connection to the SupplySystem. 

UserType* - explained in the glosary.