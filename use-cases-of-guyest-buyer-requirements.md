Guest-Buyer use cases: 

UC 2.2: Guest registration

Description: A guest can register to the system by inserting authentication details* and password.

Actors: Guest

Preconditions: 
1. The system is started up successfully and home page of the Trading System* is displayed.
2. There is no RegisteredUser* exist in the system with details which conflicts with the Guest*’s authentication details.

Postconditions:
1. The Guest authentication details and password are saved successfully in the system.
2. A proper message is displayed on screen.

MSS:
1. The Guest ask to register into the system.
2. The system ask the Guest for authentication details.
3. The Guest types his personal authentication details.
4. The system saved successfully the user authentication details.
5. The system displays a confirmation message on screen: “your personal information is saved in the system, you can login now”.

Alternative Scenarios:
2.a. The Guest regrets on performing registration and ask to go back to home page.
2.b. The system displays home page.

4.a. The Guest inserts invalid data as authentication details.
4.b. The system displays an error message accordingly and lets the opportunity to fix the inserted inputs.

*see glossary of terms

Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.2 Register to the system.
Insert valid values for the authentication details and password fields. 
Success: authentication details are saved in the system and a proper message is shown to the user.

Insert invalid values for the authentication details and password fields. 
Failure: invalid fields input message or user existence conflict message is shown to the user.

Data Sets for the Test:

Username
Password
CreditCardNumber
Outcome
Valid and is not conflicted with other username in the system.
Valid password.
Valid card number
Success.
Valid but conflicts with other username of a registered user in the system.
Valid password.
Valid card number.
Fail
Invalid username.
Valid password.
Valid card number.
Fail
Valid and is not conflicted with other username in the system.
Invalid password.
Valid card number.
Fail
Valid and is not conflicted with other username in the system.
Valid password.
Invalid card number.
Fail
Empty field
Valid password
Valid card number.
Fail


UC 2.3: Guest login

Description: A guest login to the system by inserting an identifying details and password.

Actors: Guest, RegisteredUser.

Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.
2. The identifying details and password are already saved in the system.

Postconditions:
1. The system greets the user as a registerd user for the successfully login.


MSS:
1. The Guest ask to login into the system.
2. The system ask the Guest for identifying details.
3. The Guest types his details.
4. The system congrats the RegisteredUser with a proper message after validation of the inserted details correctness.

Alternative Scenarios:
2.a. The Guest regrets on performing login and ask to go back to home page.
2.b. The system displays home page.

4.a. The Guest inserts invalid data as his details.
4.b. The system displays an error message accordingly and lets the opportunity to fix the inserted inputs.


Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.3 login to the system.
Insert valid values for the identifying details and password fields. 
Success:  a welcome message is shown to the user as a registered user.

Insert invalid values for the identifying details and password fields.  
Failure: invalid fields input message or user inexistence details message is shown to the user.

Data Sets for the Test:

Username
Password
Outcome
Valid username.
Valid password.
Success.
Invalid username.
Valid password.
Fail
Valid  username.
Invalid password.
Fail
Empty field
Valid password
Fail


UC 2.4: Guest Browsing

Description: A guest can watch on information of stores and their products.

Actors: Guest.

Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.

Postconditions:
1. Stores list and their products list are displayed for the user.


MSS:
1. The Guest ask for browsing.
2. The system displays a list of optional stores to select.
3. The Guest select a store from the list in aim to browse over its products.
4. The system displays a list of products the store offers for the Guest to watch.

Alternative Scenarios:
2.a. The Guest regrets on performing browsing and ask to go back to home page.
2.b. The system displays home page.

4.a. The Guest regrets on performing browsing over the selected store products and go back.
4.b. The system displays the stores list.


Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.3 login to the system.
Select browse → click on a store from the list.
Success:  the products list of the selected store is displayed on screen.





UC 2.5.1: Guest search products

Description: A guest search products by name, category or a keyword.

Actors: Guest.

Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.

Postconditions:
1. The proper products are displayed as the search results according to the selected search manner.


MSS:
1. The Guest ask for searching products.
2. The system displays the search manners for the Guest.
3. The Guest select ‘search by name’.
4. The system shows that the name option is selected.
5. The Guest types the product name to search.
6. The system displays products which fits the inserted name.

Alternative Scenarios:
3.a.1. The Guest select ‘search by category’.
3.a.2.  The system shows that the category option is selected.
3.a.3. The Guest choose category to search.
3.a.4. The system displays products which fits the inserted category.

3.b.1. The Guest select ‘search by keyword’.
3.b.2.  The system shows that the keyword option is selected.
3.b.3. The Guest type a keyword to search.
3.b.4. The system displays products which fits the inserted keyword.


Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.5.1. search by name
Insert a valid name for a product to search.
Success:  a products list is displayed according to the inserted name.

Insert an invalid name for a product to search.
Failure: the system shows the following message: “couldn’t find any product which matches the inserted name”.
2.5.1.a. search by category
Choose a category from the categories list for searching.
Success:  a products list is displayed according to the inserted category.

Search without choosing any category from the list.
Failure: invalid category selection message appears.
2.5.1.b. search by keyword
Insert a valid keyword for a product search.
Success:  a products list is displayed according to the inserted keyword.

Insert an invalid keyword for a product search.
Failure: the system shows the following message: “couldn’t find any product which matches the inserted keyword”.

Data Sets for the Test:

Search by Name
Search by Category
Search by keyword
Outcome
Valid name search.
-
-
Success.
-
Category is selected
-
Success.
-
-
Valid keyword search
Success.
-
Empty field
-
Fail
A name doesn’t exist
-
-
Fail
-
-
A keyword doesn’t exist
Fail


UC 2.5.2: Guest results filtering

Description: after searching products is done by a Guest, he can perform filter on the results.
	        The filter can be done by prices range, product rank, category, store rank.

Actors: Guest.

Preconditions: 
1. UC no. 2.5.1 has been done successfully on a product with multiple results.

Postconditions:
1. The proper products in the results list are displayed according to the filtering choice selected by the Guest.

MSS:
1. The Guest ask for filtering products by prices range.
2. The system let the Guest choose the requested range.
3. The Guest fills a range.
4. The system shows the products which their price stands inside the requested range.

Alternative Scenarios:
1.a.1. The Guest ask for filtering products by product rank.
1.a.2.  The system let the Guest choose the requested rank.
1.a.3. The Guest choose a rank.
1.a.4. The system shows the products which their rank fits the chosen rank.

1.b.1. The Guest ask for filtering products by category.
1.b.2.  The system let the Guest choose the requested category.
1.b.3.  The Guest choose a category.
1.b.4. The system shows the products which their category fits the chosen one.

1.c.1. The Guest ask for filtering products by store rank.
1.c.2.  The system let the Guest choose the requested rank.
1.c.3. The Guest choose a rank.
1.c.4. The system shows the products which belongs to a store with a rank that fits the chosen rank.

Acceptance Tests Ucs (positive and negative)
N/A: All of the filter options will be offered to the user as not mandatory selection fields so negative tests and data sets of inputs are irrelevant for this UC.


UC 2.6: Guest save products in Purchase Basket

Description: A guest can add products to a basket at a certain visit in a store.

Actors: Guest.

Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.
2. UC 2.5.1 has been done successfully.

Postconditions:
1. The selected product added successfully into the Purchase Basket* of the visited store.


MSS:
1. The Guest click on one of the products displayed as result of UC 2.5.1.
2. The system navigates to the product page.
3. The Guest add the product into the purchases basket.
4. The system saves the product inside the basket of the store that attributed to this product and to the user Shopping Cart*.
5. The system shows a message says it saved the product successfully in the basket.

Alternative Scenarios:
3.a. The Guest tries to add a product which is not available in the store’s stock.
3.b. The system doesn’t save the product in the basket and displays a message about it.


Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.6. save a product in the purchase basket of a certain store.
Select an available product from the results list of UC2.5.1 → add the product into basket.
Success:  a message says it successfully added to basket is appeared.

Select not available product from the results list of UC2.5.1 → add the product into basket.
Failure: error message about the addition is displayed by the system

*see glossary of terms.
 







UC 2.7: Guest watch and edit his Shopping Cart

Description: A guest should be able to watch and edit his Shopping Cart.

Actors: Guest.

Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.
2. The Shopping Cart is not empty.

Postconditions:
1. The removed product is no longer in the Shopping Cart and in the Purchases Basket of the store it belongs to.

MSS:
1. The Guest enters the Shopping Cart.
2. The system displays a list of last added products to the cart.
3. The Guest ask to remove one of the products from the Shopping Cart.
4. The product above is no longer appears in the shopping cart and suit message about the operation displayed by the system.

Alternative Scenarios:
3.1.a. The guest updates the amount of the product in the cart to a valid number which is exist in the store’s stock.
3.1.b. The update is reflected on  system screen.

3.2.a. The Guest updates the product amount to invalid amount.
3.2.b. The system shows an error message about the wrong input.


Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.7.1 edit the shopping cart (remove)
Remove a product from the shopping cart.
Success:  the product is no longer appears in the shopping cart display.
2.7.2. edit the shopping cart (update)
Change the amount of a product to buy in the cart to a valid amount.
Success: the update is reflected in the GUI.

Change the amount of a product to buy in the cart to an invalid amount.
Failure: an error message is displayed by the system.

Data Sets for the Test:

amount
Outcome
Update amount to a number greater then the amount in the store’s stock
Fail.
Update the amount of the product to non positive number.
Fail.
Update the amount to a non number character.
Fail.
Change the amount of a product to buy in the cart to a valid amount.
Success.


UC 2.8: Guest purchase products

UC 2.8.1 Purchase Type Buying

Description: A Guest buys products based on purchase type.

Actors: Guest.

Preconditions: 
1. The system is started up successfully.
2. There is a product which is available for buying in each purchase type:
	- immediate purchase.
	- public purchase.
	- lottery purchase.
3. UC 2.5.1 is done successfully for a product which stands in condition no. 2.

Postconditions:
1. The purchase is done successfully by the Guest.

MSS:
1. The Guest ask to buy a product  in immediate purchase type from the list displayed as result of UC 2.5.1.
2. The system ask the Guest for entering payment details.
3. The Guest types payment details and confirms the purchase.
4. The system create and saves a receipt of the purchase and display a message about successful purchase on screen.

Alternative Scenarios:
1.1.a. The Guest ask to buy a product  in public purchase type from the list displayed as result of UC 2.5.1.
1.1.b. The system displays the current lead price for this purchase.
1.1.c. The Guest offers the highest price until the end of the public purchase and fills payment details.
1.1.d. The public purchase time ends and system displays message about the Guest as a winner and saves proper receipt.

1.2.a. The Guest ask to buy a product  in lottery purchase type from the list displayed as result of UC 2.5.1.
1.2.b. The system ask the Guest for payment details and a valid value as price which consist his chance to win.
1.2.c. The Guest fills in the required information.
1.2.d. The Guest receive a winning message from the system and receipt is saved in the system.

Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.8.1.1 purchase product (immediate purchase)
Buy a product in immediate type and insert valid payment details.
Success:  a message about successful purchase on screen.

Buy a product in immediate type and insert invalid payment details.
fail: an error message about failing to purchase appears.
2.8.1.2 purchase product (public purchase)
Buy a product in public type and insert price that is lower than the leading price.
Success: The Guest will not be charged and will not receive winning message.

Buy a product in public type and insert price that is the 
Success: at the end of the public purchase time, the Guest sees a winning message and charging for the purchase.

Buy a product in public type and insert invalid payment details.
Failure: an error message about the invalidation appears.
2.8.1.3 purchase product (lottery purchase)
Buy a product in lottery type and insert valid payment details and price of product for 100% of chance.
Success: winning message appear after the lottery performed.

Buy a product in lottery type and insert valid payment details and price of 0 for 0% of chance to win.
Success: winning message not appear after the lottery performed and the Guest has not been charged for the product price.

Buy a product in public type and insert invalid payment details.
Failure: an error message about the invalidation appears.

Data Sets for the Test:

Payment details
Outcome
invalid
Fail.
valid
Success.


UC 2.8.2 Buying under Discount Type 

Description: A Guest buys products under different types of discount.

Actors: Guest.

Preconditions: 
1. The system is started up successfully.
2. There are 3 products which are available for buying so each  one of the stands in different discount type from the following:
	- visable discount.
	- conditional discount.
	- hidden discount.
3. UC 2.5.1 is done successfully for the above products in condition no. 2.

Postconditions:
1. The purchase is done successfully by the Guest.
2. The Guest is charged by the price of the product after the discount and according to the discount type that applicable to the purchased product.

MSS:
1. The Guest ask to buy a product  with visible discount type from the list displayed as result of UC 2.5.1.
2. The system displays the origin price, the updated value of the product price after the above discount type and the end time for the discount type.
3. The Guest types payment details and confirms the purchase.
4. The system create and saves a receipt of the purchase and display a message about successful purchase on screen.

Alternative Scenarios:
1.1.a. The Guest ask to perform a purchase under conditional discount type from the list displayed as result of UC 	2.5.1.
1.1.b. The system displays the origin price, the updated value of the product price after the above discount type 	and the end time for the discount type.
1.1.c. The Guest types payment details and confirms the purchase.
1.1.d. The system create and saves a receipt of the purchase and display a message about successful purchase on screen.

1.2.a. The Guest ask to buy a product  with hidden discount type from the list displayed as result of UC 2.5.1 by 	typing a discount code.
1.2.b. The system displays the origin price, the updated value of the product price after the above discount type.
1.2.c. The Guest types payment details and confirms the purchase.
1.2.d. The system create and saves a receipt of the purchase and display a message about successful purchase on 	screen.

Acceptance Tests Ucs (positive and negative)

Action
Data
Expected Result
2.8.2.1 purchase product (under visible discount)
Buy a product with visible discount
Success:  a message about successful purchase on screen.
The price after discount is charged.
2.8.2.2 purchase product (under conditional discount)
Perform a purchase with conditional discount.
Success:  a message about successful purchase on screen.
The price after discount is charged.
2.8.2.3 purchase product (under hidden discount)Perform a purchase with conditional discount.
Perform a purchase with hidden discount by typing a correct discount code.
Success:  a message about successful purchase on screen.
The price after discount is charged.

Perform a purchase with hidden discount and type an incorrect discount code.
Failure: an error message about the validity of the code appears.

Data Sets for the Test:

Discount code (hidden discount)
Outcome
Incorrect code.
Fail.
Correct code.
Success.

