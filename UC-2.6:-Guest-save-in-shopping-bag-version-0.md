# Guest Buyer use case

## UC 2.6: Guest save in shopping bag:

### Description: A guest can add products to a bag at a certain visit in a store.

### Actors: Guest.

### Preconditions: 
1. UC 2.4.2 has been done successfully.

### Postconditions:
1. The selected product added successfully into the user's ShoppingBag* of the visited store and to the user's shoppingCart* as well.

### Parameters: 

1. selectedProduct - the current product which its information returned by UC 2.4.2.
2. quantity - the amount of selectedProduct items the user request to add into the shopping bag.

### Actions:
1. The Guest ask to add the selectedProduct to his shopping bag. 
2. The system checks the amount of selectedProduct in its store's stock.
3. If the product is available in the store’s stock:
   1. The system ask the user to enter the requested quantity of the product to add into the shopping bag.
   2. The user enter the quantity to add.
   3. The system validates the entered quantity.
   4. If the quantity is valid:
      1. The system adds amount of quantity items of the selectedProduct into the shopping bag.
      2. The system updates the bag inside the shopping cart with the added selectedProduct.
      3. The system indicate that the selectedProduct was successfully added to the shopping bag.
   5. If the entered quantity is not valid:
      1. The system indicate that it failed to add the selectedProduct into the shopping bag.
4. If the product is not available in the store’s stock:
   1. The system indicates that the product is not available in store's stock so process failed.

![](https://user-images.githubusercontent.com/37221013/77194745-29d57280-6ae9-11ea-874c-df79c686d35b.png)


### System sequence diagram: 
![](https://plantuml-server.kkeisuke.app/png/ZPB1IWCn48RlUOhnreBs8FIoe1HBaOA7GlKa7a8osuPkavYPBFRjdUu6hRRYGaY6V_9_aqao8zQ9yxvHKLPdNDIUuJ4ZiVeXhG_4k5SgOGsXnTJlkUxbYl0zepS8eOQNEVWmWTl9L6d3hjMC1TZDD_U5LO6szZaywCqefc2pONfonA_kRQm0lgobC9JWnEveyI66fLzpCBlgpcpHx9RrgeSLUHZRuhcc6uPY1kU1ZZIHBno4T8jIRXjYT7xpHqF3olx3dikB38KNbB2wUw-0KqPrgLDi2E5gzBlP7dpIyJUgrcBfqkSyXTvAwZXc4ihV-WG0.png)
