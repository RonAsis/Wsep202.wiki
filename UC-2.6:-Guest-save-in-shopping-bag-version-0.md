# Guest Buyer use case

## UC 2.6: Guest save in shopping bag:

### Description: A guest can add products to a bag at a certain visit in a store.

### Actors: User.

### Preconditions: 
1. UC 2.4.2 has been done successfully.

### Postconditions:
1. The user is a Guest in the system.
1. The selected product added successfully into the user's [Shopping Bag](https://github.com/RonAsis/Wsep202/wiki/Glossary#-shopping-bag-) of the visited store and to the user's [shopping Cart](https://github.com/RonAsis/Wsep202/wiki/Glossary#-shopping-cart-) as well.

### Parameters: 
1. selectedProduct - the current product which its information returned by UC 2.4.2.
2. quantity - the amount of selectedProduct items the user request to add into the shopping bag.
3. storeId - the id of the store the product belongs to.
4. username - the username the user logged in with.

### Actions:
1. The user ask to add the selectedProduct to his shopping bag. 
2. The system checks the amount of selectedProduct in the store with store id's stock.
3. If the product is available in the store’s stock:
   1. The system ask the user to enter the requested quantity of the product to add into the shopping bag.
   2. The user enter the quantity to add.
   3. The system validates the entered quantity.
   4. If the quantity is valid (quantity is a number smaller than amount in stock):
      1. The system adds amount of quantity items of the selectedProduct into the shopping bag.
      2. The system updates the bag inside the shopping cart with the added selectedProduct.
      3. The system indicate that the selectedProduct was successfully added to the shopping bag.
   5. If the entered quantity is not valid:
      1. The system indicate that it failed to add the selectedProduct into the shopping bag.
4. If the product is not available in the store’s stock:
   1. The system indicates that the product is not available in store's stock so process failed.

### Acceptance Tests UC (positive and negative):
[UC 2.6: Guest save in shopping bag acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.6:-Guest-save-in-shopping-bag-acceptance-tests)


### System sequence diagram: 
![](https://plantuml-server.kkeisuke.app/svg/VL11YW913Bpd5JcwCCv1zkH1P3rvMr0VaEt4fR6ds-sa1_pzzWoZmY1U0gcgL1NPgb6sqWMWOYcMxaSoa3FVamcUj6xNAl3ENoaQ7cvgqa6MCwPUyYXe9dIDfnt6rEAg_MnNC52ut3n8OZwcB_fTb4f4wgHHIrdstFoLQktjrgW4SIRydHCNPn_F8bCkK32SgT37ETIEpiDq5wJ8U4z0hzXJy0muMUAoLXoghb6BSw8A4bHUyMVo0IGoiCnxlKN6Hy2sNjOt_mC0.svg)