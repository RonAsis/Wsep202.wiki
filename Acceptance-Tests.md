# Acceptance Tests

## Use Case 2: Guest Buyer:
###  UC 2.2 - Register(positive case):
1. Navigate to "Register" page.
2. Insert valid authentication details.
3. Press "Register" button.
OUTCOME: show success message.

###  UC 2.2 - Register(negative case):
1. Navigate to "Register" page.
2. Insert invalid authentication details.
3. Press "Register" button.
OUTCOME: show error message.

###  UC 2.3 - Login(positive case):
1. Navigate to "Login" page.
2. Insert valid authentication details.
3. Press "Login" button.
OUTCOME: show success message.

###  UC 2.3 - Login(negative case):
1. Navigate to "Login" page.
2. Insert invalid authentication details.
3. Press "Login" button.
OUTCOME: show error message.

###  UC 2.4 - Information watch(positive case):
1. Navigate to "Stores"/"Products" page.
OUTCOME: show stores/products information.

###  UC 2.5 - Search and filtering(positive case):
1. Navigate to "Products" page.
2. Insert input(name of product/key words) to the search textbox or search by category scroller.
3. Use filters(range price, product rank, category,  store rank).
OUTCOME: show the relevant products.

###  UC 2.6 - Save product in shopping cart(positive case):
<u>Scenario 1:</u>
1. Navigate to "Stores" page.
2. Choose a store.
3. Choose a product to add to cart.
4. Choose products' amount.
5. Press "Add to shopping-cart" button.
OUTCOME: navigates to "Sopping-cart" page and shows the chosen product with it's proper amount in the cart.
<u>Scenario 2:</u>
1. Navigate to "Products" page.
2. Choose a product to add to cart.
3. Choose products' amount.
4. Press "Add to shopping-cart" button.
OUTCOME: navigates to "Sopping-cart" page and shows the chosen product with it's proper amount in the cart.

###  UC 2.7 - Watch and edit shopping cart(positive case):
<u>Scenario 1(edit):</u>
1. Navigate to "Sopping-cart" page.
2. Choose a product to edit it's amount.
3. Edit products' amount.
OUTCOME: products' amount changed in the shopping-cart.
<u>Scenario 2(watch):</u>
1. Navigate to "Sopping-cart" page.
OUTCOME: show shopping-cart information. 

###  UC 2.8 - Purchase products(positive case):
1. Navigate to "Sopping-cart" page.
2. Press "Purchase Shopping Cart" button.
3. Insert valid authentication details.
4. Press "Purchase" button.
OUTCOME: show success message. (DIDN'T WORK)


