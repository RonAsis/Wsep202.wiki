*Guest-Buyer use cases: *

**Use Case 2.2: Guest registration**

*Description*: A guest can register to the system by inserting
**authentication details\*** and password.

*Actors:* Guest

*Preconditions*:

1\. The system is started up successfully and home page of the **Trading
System\*** is displayed.

*Postconditions*:

1\. The Guest authentication details and password are saved successfully
in the system.

2\. A proper message is displayed on screen.

*Parameters:* authentication details.

*Actions:*

1\. The Guest choose to register into the system.

2\. The system ask the Guest for inserting authentication details.

3\. The Guest types his personal authentication details.

4\. The system checks there is no other already registered user in system
with the same inserted authentication details.

5\. If there is no such conflicted user in the system:

1\. The system saved successfully the user authentication details.

2\. The system displays a confirmation message on screen.

6\. If there is such already registered user with the same details:

1\. The system displays an error message accordingly.

**\*see glossary of terms**

**Acceptance Tests Ucs (positive and negative)**

  ----------------------------- --------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
  **Action**                    **Data**                                                                    **Expected** **Result**
  2.2 Register to the system.   Insert valid values for the authentication details and password fields.     Success: authentication details are saved in the system and a proper message is shown to the user.
                                Insert invalid values for the authentication details and password fields.   Failure: invalid fields input message or user existence conflict message is shown to the user.
  ----------------------------- --------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------

**System sequence diagram:**

![](https://plantuml-server.kkeisuke.app/png/XPBD3e8m48JlVOfwWuClOA91O-9TuybJXOasASMqMmrlxmfL1Fovb6GxytLdGkP9EGgb4K85gcmeZt3YmZETwuko93S1ddgJNUq9fL0vwQiYH4LpokaYNizay72p-GqchqeaQQUF\_lRpPiWT-BhXV9NBAHiQINoWVRp0KFvpqfeELSToE6bMkMGPw0pBMHNfogv1IXkV2Yd\_nVr76Auppg\_zDZ9GV2XWd4WeGtBoRkCzlzIw2ZNSKrZikRhaqLylMSI-68EgUmWq3DQEruBna9-tweWs62DW2v7nmV\_V7G00.png)

**Use Case 2.3: Guest login**

*Description*: A guest login to the system by inserting an identifying
details and password.

*Actors:* Guest, RegisteredUser.

*Preconditions*:

1\. The system is started up successfully and home page of the Trading
System is displayed.

*Postconditions*:

1\. The user is logged in successfully in the system.

*Parameters:* identifying details.

*Actions:*

1\. The Guest choose to login into the system.

2\. The system ask the Guest for identifying details.

3\. The Guest types his identifying details.

4\. The system checks existence of such user in the system.

5\. If found such user in the system with this identifying details:

1\. The system login the user as a BuyerRegisteredUser

2\. The system congrats the BuyerRegisteredUser with a proper message.

6\. If there is no such user in the system:

1\. The system display proper error message.

**Acceptance Tests Ucs (positive and negative)**

  -------------------------- ------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------
  **Action**                 **Data**                                                                 **Expected** **Result**
  2.3 login to the system.   Insert valid values for the identifying details and password fields.     Success: a welcome message is shown to the user as a registered user.
                             Insert invalid values for the identifying details and password fields.   Failure: invalid fields input message or user inexistence details message is shown to the user.
  -------------------------- ------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------

**System sequence diagram:**

**Use Case 2.4: Guest Browsing**

*Description*: A guest can watch on information of stores and their
products.

*Actors:* Guest.

*Preconditions*:

1\. The system is started up successfully and home page of the Trading
System is displayed.

*Postconditions*:

1\. Stores list and their products list are displayed for the user.

*Parameters:* storesList\[i\] – the store that the Guest select to
browse at.

-1&lt;i&lt;amount of stores in the list.

*Actions:*

1\. The Guest ask for browsing.

2\. The system get a list of optional stores which are available to
select.

3\. The Guest select a store from the list in aim to browse over its
products.

4\. The system returns a list of products the store offers for the Guest
to watch.

**Acceptance Tests Ucs (positive and negative)**

  -------------------------- ------------------------------------------------- --------------------------------------------------------------------------
  **Action**                 **Data**                                          **Expected** **Result**
  2.3 login to the system.   Select browse → click on a store from the list.   Success: the products list of the selected store is displayed on screen.
  -------------------------- ------------------------------------------------- --------------------------------------------------------------------------

**System sequence diagram:**

**UC 2.5.1: Guest search products**

*Description*: A guest search products by name, category or a keyword.

*Actors:* Guest.

*Preconditions*:

1\. The system is started up successfully and home page of the Trading
System is displayed.

*Postconditions*:

1\. The proper products are displayed as the search results according to
the selected search manner.

*Parameters:* **filterValue\*** = {some name, some category, some
keyword.}

*Actions:*

1\. The Guest ask for searching products.

2\. The system displays the search manners for the Guest

3\. If the Guest select ‘search by name’:

1\. The system shows that the name option is selected.

2\. The Guest types the product name as filterValue to search.

3\. If the inserted name match some product:

1.The system returns products which fits the inserted name.

4\. If the inserted name doesn’t match any product:

1\. The system displays proper error message.

4\. If the Guest select ‘search by category’:

1\. The system shows that the category option is selected.

2\. The Guest choose category as filterValue to search.

3\. The system returns products which fits the inserted category.

5\. If the Guest select ‘search by keyword’:

1\. The system shows that the keyword option is selected.

2\. The Guest type a keyword as filterValue to search.

3\. If the inserted keyword match some product:

1.The system returns products which fits the inserted keyword.

4\. If the inserted keyword doesn’t match any product:

1\. The system displays proper error message.

**Acceptance Tests Ucs (positive and negative)**

  ----------------------------- ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------
  **Action**                    **Data**                                                    **Expected** **Result**
  2.5.1. search by name         Insert a valid name for a product to search.                Success: a products list is displayed according to the inserted name.
                                Insert an invalid name for a product to search.             Failure: the system shows the following message: “couldn’t find any product which matches the inserted name”.
  2.5.1.a. search by category   Choose a category from the categories list for searching.   Success: a products list is displayed according to the inserted category.
                                Search without choosing any category from the list.         Failure: invalid category selection message appears.
  2.5.1.b. search by keyword    Insert a valid keyword for a product search.                Success: a products list is displayed according to the inserted keyword.
                                Insert an invalid keyword for a product search.             Failure: the system shows the following message: “couldn’t find any product which matches the inserted keyword”.
  ----------------------------- ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------

**System sequence diagram:**

**UC 2.5.2: Guest results filtering**

*Description*: after searching products is done by a Guest, he can
perform filter on the results.

**The filter can be done by prices range, product rank, category, store
rank.**

*Actors:* Guest.

*Preconditions*:

1\. UC no. 2.5.1 has been done successfully on a product with multiple
results.

*Postconditions*:

1\. The proper products in the results list are displayed according to
the filtering choice selected by the Guest.

*Parameters:* **filterType\***.

*Actions:*

1\. If the Guest choose to filter products by prices range as filterType:

1\. The system ask for the requested range.

2\. The Guest fills a range.

3\. The system returns the products which their price stands inside the
requested range.

2\. If the Guest ask for filtering products by product rank as
filterType:

1\. The system asks for the requested rank.

2\. The Guest choose a rank.

3\. The system returns products which their rank fits the chosen rank.

3\. If the Guest ask for filtering products by category:

1\. The system asks for the requested category.

2\. The Guest choose a category.

3\. The system returns products which their category fits the chosen one.

4\. If the Guest ask for filtering products by store rank:

1\. The system asks for the requested rank.

2\. The Guest choose a rank.

3\. The system returns products which belongs to a store with a rank that
fits the chosen rank.

**Acceptance Tests Ucs (positive and negative)**

  --------------------------------- ------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------
  **Action**                        **Data**                                                                                    **Expected** **Result**
  2.5.2. filter by prices range     Change the filter criteria to “filter by prices range” → insert a valid range → apply.      Success: only the proper products are displayed according to the filter criteria.
                                    Change the filter criteria to “filter by prices range” → insert an invalid range → apply.   Failure: the system shows proper error message.
  2.5.2.a. filter by product rank   Change the filter criteria to “filter by product rank” → insert a valid rank → apply.       Success: only the proper products are displayed according to the filter criteria.
                                    Change the filter criteria to “filter by product rank” → insert an invalid rank → apply.    Failure: the system shows proper error message.
  2.5.2.b. filter by category       Change the filter criteria to “filter by category” → choose a category → apply.             Success: only the proper products are displayed according to the filter criteria.
                                    Change the filter criteria to “filter by category” → leave field empty → apply.             Failure: the system shows proper error message.
  2.5.2.b. filter by store rank     Change the filter criteria to “filter by store rank” → insert a valid rank → apply.         Success: only the proper products are displayed according to the filter criteria.
                                    Change the filter criteria to “filter by store rank” → insert an invalid rank → apply.      Failure: the system shows proper error message.
  --------------------------------- ------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------

**UC 2.6: Guest save products in ShoppingBag**

*Description*: A guest can add products to a bag at a certain visit in a
store.

*Actors:* Guest.

*Preconditions*:

1\. The system is started up successfully and home page of the Trading
System is displayed.

2\. UC 2.5.1 has been done successfully.

*Postconditions*:

1\. The selected product added successfully into the **ShoppingBag\*** of
the visited store and to **shoppingCart\*** as well.

*Parameters:* productsList\[i\]

0&lt;i&lt;amount of products in the list.

*Actions:*

1\. The Guest click on productsList\[i\] one of the products displayed as
result of UC 2.5.1.

2\. The system navigates to the product page.

3\. The Guest add the product into the shopping bag.

4\. If the product is available in the store’s stock:

1\. The system saves the product inside the bag of the store that
attributed to this product.

2\. The system saves the product inside the user **Shopping Cart\***.

3\. The system shows a message says it saved the product successfully in
the bag.

4\. If the product is not available in the store’s stock:

1\. The system displays a message says the product is not available in
stock of the store.

**Acceptance Tests Ucs (positive and negative)**

  ------------------------------------------------------------- ---------------------------------------------------------------------------------------------- ----------------------------------------------------------------------
  **Action**                                                    **Data**                                                                                       **Expected** **Result**
  2.6. save a product in the shopping bag of a certain store.   Select an available product from the results list of UC2.5.1 → add the product into bag.       Success: a message says it successfully added to bag is appeared.
                                                                Select not available product from the results list of UC2.5.1 → add the product into basket.   Failure: error message about the addition is displayed by the system
  ------------------------------------------------------------- ---------------------------------------------------------------------------------------------- ----------------------------------------------------------------------

**\*see glossary of terms.**

**System sequence diagram: **

**UC 2.7: Guest watch and edit his Shopping Cart**

*Description*: A guest should be able to watch and edit his Shopping
Cart.

*Actors:* Guest.

*Preconditions*:

1\. The system is started up successfully and home page of the Trading
System is displayed.

2\. The Shopping Cart is not empty.

*Postconditions*:

1\. The removed product is no longer in the Shopping Cart and in the
Purchases Basket of the store it belongs to.

*Parameters:* None.

*Actions:*

1\. The Guest ask to enter the Shopping Cart.

2\. The system returns a list of the products in the cart.

3\. The Guest ask to remove one of the products from the Shopping Cart.

4\. The product above is no longer appears in the shopping cart.

5\. Proper message about the operation displayed by the system.

**Acceptance Tests Ucs (positive and negative)**

  ------------------------------------- ------------------------------------------ -------------------------------------------------------------------------
  **Action**                            **Data**                                   **Expected** **Result**
  2.7 edit the shopping cart (remove)   Remove a product from the shopping cart.   Success: the product is no longer appears in the shopping cart display.
  ------------------------------------- ------------------------------------------ -------------------------------------------------------------------------

**System sequence diagram:**

**UC 2.8: Guest purchase products**

**UC 2.8.1 Purchase Type Buying**

*Description*: A Guest buys products based on purchase type.

*Actors:* Guest.

*Preconditions*:

1\. The system is started up successfully.

2\. There is a product which is available for buying in each purchase
type:

- immediate purchase.

- public purchase.

- lottery purchase.

3\. UC 2.5.1 is done successfully for a product which stands in condition
no. 2.

*Postconditions*:

1\. The purchase is done successfully by the Guest.

*MSS:*

1\. The Guest ask to buy a product in immediate purchase type from the
list displayed as result of UC 2.5.1.

2\. The system ask the Guest for entering payment details.

3\. The Guest types payment details and confirms the purchase.

4\. The system create and saves a receipt of the purchase and display a
message about successful purchase on screen.

*Alternative Scenarios:*

1.1.a. The Guest ask to buy a product in public purchase type from the
list displayed as result of UC 2.5.1.

1.1.b. The system displays the current lead price for this purchase.

1.1.c. The Guest offers the highest price until the end of the public
purchase and fills payment details.

1.1.d. The public purchase time ends and system displays message about
the Guest as a winner and saves proper receipt.

1.2.a. The Guest ask to buy a product in lottery purchase type from the
list displayed as result of UC 2.5.1.

1.2.b. The system ask the Guest for payment details and a valid value as
price which consist his chance to win.

1.2.c. The Guest fills in the required information.

1.2.d. The Guest receive a winning message from the system and receipt
is saved in the system.

**Acceptance Tests Ucs (positive and negative)**

  ----------------------------------------------- --------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------
  **Action**                                      **Data**                                                                                                  **Expected** **Result**
  2.8.1.1 purchase product (immediate purchase)   Buy a product in immediate type and insert valid payment details.                                         Success: a message about successful purchase on screen.
                                                  Buy a product in immediate type and insert invalid payment details.                                       fail: an error message about failing to purchase appears.
  2.8.1.2 purchase product (public purchase)      Buy a product in public type and insert price that is lower than the leading price.                       Success: The Guest will not be charged and will not receive winning message.
                                                  Buy a product in public type and insert price that is the                                                 Success: at the end of the public purchase time, the Guest sees a winning message and charging for the purchase.
                                                  Buy a product in public type and insert invalid payment details.                                          Failure: an error message about the invalidation appears.
  2.8.1.3 purchase product (lottery purchase)     Buy a product in lottery type and insert valid payment details and price of product for 100% of chance.   Success: winning message appear after the lottery performed.
                                                  Buy a product in lottery type and insert valid payment details and price of 0 for 0% of chance to win.    Success: winning message not appear after the lottery performed and the Guest has not been charged for the product price.
                                                  Buy a product in public type and insert invalid payment details.                                          Failure: an error message about the invalidation appears.
  ----------------------------------------------- --------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------

Data Sets for the Test:

  --------------------- -------------
  **Payment details**   **Outcome**
  invalid               Fail.
  valid                 Success.
  --------------------- -------------

**UC 2.8.2 Buying under Discount Type **

*Description*: A Guest buys products under different types of discount.

*Actors:* Guest.

*Preconditions*:

1\. The system is started up successfully.

2\. There are 3 products which are available for buying so each one of
the stands in different discount type from the following:

- visable discount.

- conditional discount.

- hidden discount.

3\. UC 2.5.1 is done successfully for the above products in condition no.
2.

*Postconditions*:

1\. The purchase is done successfully by the Guest.

2\. The Guest is charged by the price of the product after the discount
and according to the discount type that applicable to the purchased
product.

*MSS:*

1\. The Guest ask to buy a product with visible discount type from the
list displayed as result of UC 2.5.1.

2\. The system displays the origin price, the updated value of the
product price after the above discount type and the end time for the
discount type.

3\. The Guest types payment details and confirms the purchase.

4\. The system create and saves a receipt of the purchase and display a
message about successful purchase on screen.

*Alternative Scenarios:*

1.1.a. The Guest ask to perform a purchase under conditional discount
type from the list displayed as result of UC 2.5.1.

1.1.b. The system displays the origin price, the updated value of the
product price after the above discount type and the end time for the
discount type.

1.1.c. The Guest types payment details and confirms the purchase.

1.1.d. The system create and saves a receipt of the purchase and display
a message about successful purchase on screen.

1.2.a. The Guest ask to buy a product with hidden discount type from the
list displayed as result of UC 2.5.1 by typing a discount code.

1.2.b. The system displays the origin price, the updated value of the
product price after the above discount type.

1.2.c. The Guest types payment details and confirms the purchase.

1.2.d. The system create and saves a receipt of the purchase and display
a message about successful purchase on screen.

**Acceptance Tests Ucs (positive and negative)**

  ----------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------ -------------------------------------------------------------------
  **Action**                                                                                      **Data**                                                                       **Expected** **Result**

  2.8.2.1 purchase product (under visible discount)                                               Buy a product with visible discount                                            Success: a message about successful purchase on screen.
                                                                                                                                                                                 
                                                                                                                                                                                 The price after discount is charged.

  2.8.2.2 purchase product (under conditional discount)                                           Perform a purchase with conditional discount.                                  Success: a message about successful purchase on screen.
                                                                                                                                                                                 
                                                                                                                                                                                 The price after discount is charged.

  2.8.2.3 purchase product (under hidden discount)Perform a purchase with conditional discount.   Perform a purchase with hidden discount by typing a correct discount code.     Success: a message about successful purchase on screen.
                                                                                                                                                                                 
                                                                                                                                                                                 The price after discount is charged.

                                                                                                  Perform a purchase with hidden discount and type an incorrect discount code.   Failure: an error message about the validity of the code appears.
  ----------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------ -------------------------------------------------------------------

Data Sets for the Test:

  ------------------------------------- -------------
  **Discount code (hidden discount)**   **Outcome**
  Incorrect code.                       Fail.
  Correct code.                         Success.
  ------------------------------------- -------------

