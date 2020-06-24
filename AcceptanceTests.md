# Acceptance Tests
[Use Case 2: Guest Buyer](AcceptanceTests#UC2)

[Use Case 3: Buyer Registered](AcceptanceTests#UC3)

[Use Case 4: Seller Store Owner](AcceptanceTests#UC4)

[Use Case 5: Seller Store Manager](AcceptanceTests#UC5)

[Use Case 6: System Administrator](AcceptanceTests#UC6)

[Use Case 7: Money Collection System](AcceptanceTests#UC7)

[Use Case 8: Supplying products](AcceptanceTests#UC8)

**<h2 id="UC2">Use Case 2: Guest Buyer</h2>**
### UC 2.2 - Register(positive case):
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

###  UC 2.8 - Purchase products(negative case):
1. Navigate to "Sopping-cart" page.
2. Press "Purchase Shopping Cart" button.
3. Insert invalid authentication details.
4. Press "Purchase" button.
OUTCOME: show error message.

**<h2 id="UC3">Use Case 3 : Buyer Registered</h2>**
###  UC 3.1 - Logout(positive case):
<u>Scenario 1(NO):</u>
1. Navigate to "Logout" page.
2. Press "No" button.
OUTCOME: navigate back to "Products" page.

<u>Scenario 1(YES):</u>
1. Navigate to "Logout" page.
2. Press "Yes" button.
OUTCOME: navigate back to "Login" page.

###  UC 3.2 - Open store(positive case):
1. Navigate to "Open-Store" page.
2. Insert valid authentication details.
3. Press "Open Store" button.
OUTCOME: navigate to "Owned Stores" page which contains the new store we opened.

###  UC 3.7 - View personal purchase history(positive case):
1. Navigate to "History-purchase" page.
OUTCOME: show receipts information. 

**<h2 id="UC4">Use Case 4: Seller Store Owner</h2>**
###  UC 4.1 - Managing store’s products(positive case):
<u>Scenario 1(adding/editing a product):</u>
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Add new product" button.
5. Insert valid authentication details.
6. Press "Add/Edit product" button.
OUTCOME: show success message. 

<u>Scenario 2(remove a product):</u>
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Choose a product.
4. Press "X" button.
OUTCOME: the product is deleted. 

###  UC 4.2 - Managing store’s purchase policy(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Edit purchase" button.
5. Press "Add\Edit" button.
6. Choose the policy you want to add or edit.
OUTCOME: a Page with the needed policy opens.

###  UC 4.2 - Managing store’s discount policy(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Edit discount" button.
5. Press "Add\Edit" button.
6. Choose the policy you want to add or edit.
OUTCOME: a Page with the needed policy opens.

###  UC 4.3 - Appointing a new store owner(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Owners" button.
5. Choose an owner from the scrolled list of user names.
6. Press "Add owner" button.
OUTCOME: show success message and the name of the new owner in the "Username" list.

### UC 4.4 - remove appointed owner(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Owners" button.
5. Choose one of the owners that was appointed by you.
6. Press "Remove owner" button.
OUTCOME: show success message and the name of the new owner in the "Username" list.

###  UC 4.5 - Appointing a new store manager(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Managers" button.
5. Choose a manager from the scrolled list of user names.
6. Press "Add manager" button.
OUTCOME: show success message and the chosen owner is removed and his appointed owners and managers. 

###  UC 4.6 - Setting and editing the permissions for an appointed manager(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Managers" button.
5. Navigate to a manager from "Username" list.
6. Choose a permission to add from the scrolled list of permissions.
7. Press "Add permission" button.
OUTCOME: the permission was added to the list of permissions under the specific manager name.

###  UC 4.7 - Removing a store manager(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Managers" button.
5. Navigate to a manager from "Username" list.
6. Press "Remove manager" button.
OUTCOME: the permission was added to the list of permissions under the specific manager name.

###  UC 4.10 - Viewing store’s purchase history(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "View Purchase History" button.
OUTCOME: show receipts information. 

**<h2 id="UC5">Use Case 5: Seller Store Manager</h2>**
###  UC 5.1 - Validate permissions of Store Manager(positive case):
1. Navigate to "Owned-stores" page.
2. Choose a store.
3. Press "Edit Store" button.
4. Press "Managers" button.
5. Navigate to a manager from "Username" list.
6. See what permissions this manager has.

**<h2 id="UC6">Use Case 6: System Administrator</h2>**
###  UC 6.4 - View store and buyer's purchase history
1. Navigate to "purchase-history" page.
OUTCOME: show receipts information.

###  UC 6.5 - View system behavior information
1. Navigate to "Visitor-Daily" page.
2. Choose the start date and end date.
OUTCOME: show a table of 10 users (press next for next 10)  

**<h2 id="UC7">Use Case 7: Money Collection System</h2>**
###  UC 7 - Charge money(positive case):
1. Navigate to "Shopping-cart" page.
2. Press "Purchase Shopping Cart" button.
3. Insert valid authentication details.
4. Press "Purchase" button.
OUTCOME: show success message. (DIDN'T WORK)

###  UC 7 - Charge money(negative case):
1. Navigate to "Shopping-cart" page.
2. Press "Purchase Shopping Cart" button.
3. Insert invalid authentication details.
4. Press "Purchase" button.
OUTCOME: show error message.

**<h2 id="UC8">Use Case 8: Supplying products</h2>**
###  UC 8 - Supplying products(positive case):
1. Navigate to "Shopping-cart" page.
2. Press "Purchase Shopping Cart" button.
3. Insert valid authentication details (billing address, payment details).
4. Press "Purchase" button.
OUTCOME: show a confirmation message.