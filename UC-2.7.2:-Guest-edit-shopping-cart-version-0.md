# Guest Buyer use case

## UC 2.7: Guest watch and edit shopping cart

## UC 2.7.2: Guest edit shopping cart

### Description: A guest should be able to remove products from its Shopping Cart.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
2. The Shopping Cart is not empty.

### Postconditions:
1. The removed product is no longer in the Shopping Cart and in the Shopping Bag of the store it belongs to.

### Parameters: 
1. selectedProduct - The product the user request to remove from the Shopping Cart.

### Actions:
1. The user enter the Shopping Cart.
2. The system returns a list of all the products in the cart.
3. The user ask to remove selectedProduct from the Shopping Cart.
4. If selectedProduct is one of the products list inside the shopping cart:
   1. The system removes selectedProduct from the shopping cart.
   2. The system removes selectedProduct from the shopping bag it belongs to.
   3. The system show indication that the selectedProduct removed successfully.
5. If selectedProduct is not in the products list inside the shopping cart:
   1. The system shows indication that it failed to remove selectedProduct.

### Acceptance Tests UC (positive and negative):
[UC 2.7.2: Guest edit shopping cart acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.7.2:-Guest-edit-shopping-cart-acceptance-tests)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP1D2W8n38NtFKMMkfWBp4861DU2U83QPhJGFvfqmDkRcGuenKq3B-zzIJeHwy8rUALqvHHhU61HMJHdNDQHuKwTS7iJOr3Qi5iqOpCejHOOJdjx18oCvIovm_7htREj3E9UKoDuHmnfXboIhOO9N0HwfPnTV88HHiCFF_Y28IruAIbiCmWz6aPxRGGPwHaw4Tm6tdW0_GvKZK4YwIZqXF37CcldHRROtuFHgaaU-SSF.png)
