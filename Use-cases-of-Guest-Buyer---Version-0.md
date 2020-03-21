# Guest-Buyer use cases: 

## Use Case 2.2: Guest registration

### Description: A guest can register to the system by inserting authentication details* and password.

### Actors: Guest

### Preconditions: 
1. The system is started up successfully and home page of the **Trading System*** is displayed.

### Postconditions:
1. The Guest authentication details and password are saved successfully in the system.
2. A proper message is displayed on screen.

### Parameters: authentication details.

### Actions:
1. The Guest choose to register into the system.
2. The system ask the Guest for  inserting authentication details.
3. The Guest types his personal authentication details.
4. The system checks there is no other already registered user in system with the same inserted  authentication details.
5. If there is no such conflicted user in the system:
   1. The system saved successfully the user authentication details.
   2. The system displays a confirmation message on screen.
6. If there is such already registered user with the same details:
   1.  The system displays an error message accordingly.

***see glossary of terms


![](https://user-images.githubusercontent.com/37221013/77193719-5d170200-6ae7-11ea-82f4-ce13c3df5de3.png)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/XPBD3e8m48JlVOfwWuClOA91O-9TuybJXOasASMqMmrlxmfL1Fovb6GxytLdGkP9EGgb4K85gcmeZt3YmZETwuko93S1ddgJNUq9fL0vwQiYH4LpokaYNizay72p-GqchqeaQQUF_lRpPiWT-BhXV9NBAHiQINoWVRp0KFvpqfeELSToE6bMkMGPw0pBMHNfogv1IXkV2Yd_nVr76Auppg_zDZ9GV2XWd4WeGtBoRkCzlzIw2ZNSKrZikRhaqLylMSI-68EgUmWq3DQEruBna9-tweWs62DW2v7nmV_V7G00.png)

## Use Case 2.3: Guest login

### Description: A guest login to the system by inserting an identifying details and password.

### Actors: Guest, RegisteredUser.

### Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.

### Postconditions:
1. The user is logged in successfully in the system.

### Parameters: identifying details.

### Actions:
1. The Guest choose to login into the system.
2. The system ask the Guest for identifying details.
3. The Guest types his identifying details.
4. The system checks existence of such user in the system.
5. If found such user in the system with this  identifying details:
	1. The system login the user as a BuyerRegisteredUser
	2. The system congrats the BuyerRegisteredUser with a proper message.
6. If there is no such user in the system:
	1. The system display proper error message.

![](https://user-images.githubusercontent.com/37221013/77194067-e6c6cf80-6ae7-11ea-910e-5f20c5c0b787.png)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/ZP712i8m38RlUOfucmTVOA0C4RmhdZpLDPP0rqcR2djxopQSsthmqfQ_-R_yQQiWoajiB82AqhhOFCZ3AsbSyqivmNEa83FbsWMX1k3UxWx3TOcsDUmArkI4dnqxSo9HRCCML2tyLa8Zg5-JRu2K60FvSl-7VUmwR3y03XSodCwUTB6krxHKG5cPkG1nHJKanzYHdwfkAMWs8UAomvStlKy_PeQOoKSs46xo0IUWYzO2EPqRi4fw-j8F.png)
## Use Case 2.4: Guest Browsing

### Description: A guest can watch on information of stores and their products.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.

### Postconditions:
1. Stores list and their products list are displayed for the user.

### Parameters: storesList[i] – the store that the Guest select to browse at. 
		-1<i<amount of stores in the list.

### Actions:
1. The Guest ask for browsing.
2. The system get a list of optional stores which are available to select.
3. The Guest select the store storeList[i] from the list in aim to browse over its products.
4. The system returns a list of products the store offers for the Guest to watch.

![](https://user-images.githubusercontent.com/37221013/77194284-5ccb3680-6ae8-11ea-8fc0-88650ac3209a.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/ZP712iCW44Jl-GgFwQ4_46X9JwNGGo77a8FHfGY9YhkczEyhLaYb2NXH67VUpc2Bn1tvUQegxibeFu_WAXiq9PJbcjZL0rAcT6yac8D1a5euGHg9v_6SdXk6P1pWNI4rfz6P5q8NbVgmEXFgU_rudq2NQTgTbx1328WO8ziUCVsmuVhBR9sHNb2M-f6qcwvNQA-6uXe1W6M0WbvPGfQoRPPhGSlmiHy0.png)
## Use Case 2.5: Guest search and filter products

## Use Case 2.5.1: Guest search products

### Description: A guest search products by name, category or a keyword.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.

### Postconditions:
1. The proper products are displayed as the search results according to the selected search manner.

### Parameters: searchType* = { name,  category,  keyword.}, searchValue*={some name, some category, some keyword}

### Actions:
1. The Guest ask for searching products.
2. The system displays the search manners for the Guest
3. If the Guest select ‘search by name’:
	1. The system shows that the name option is selected.
	2. The Guest types the product name as searchValue to search.
	3. If the inserted name match some product:
		1.The system returns products which fits the inserted name.
	4. If the inserted name doesn’t match any product:
		1. The system displays proper error message.
4. If the Guest select ‘search by category’:
	1. The system shows that the category option is selected.
	2. The Guest choose category as searchValue  to search.
	3. The system returns products which fits the inserted category.
5. If the Guest select ‘search by keyword’:
	1.  The system shows that the keyword option is selected.
	2. The Guest type a keyword as searchValue  to search.
	3. If the inserted keyword match some product:
		1.The system returns products which fits the inserted keyword.
	4. If the inserted keyword doesn’t match any product:
		1. The system displays proper error message.

![](https://user-images.githubusercontent.com/37221013/77194442-a9af0d00-6ae8-11ea-88d9-989f28fec055.png)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/hPB12i8m38RlVOeU9-WB32P33nuK4HJljGqwxDRHf4hVthAERJeH1bvA-PFy_nT8ZYGikL8puSXKhho0PK9IyH04VEC0YJKlNopvqID1cVBQ6kKauQv0IZC4OUNjq6ehdqJXv6kOn-zPQ0UptZRwCA69zxrPLeaIMAmDqooWquJZe7teJtubyCujs3LRT6vCmISE0utm1YH3zMgidmArRcV-23RYkeD_6gkcO6tZo3-fAlL57IZnR5WU6iDzlG00.png)
## Use Case 2.5.2: Guest results filtering

### Description: after searching products is done by a Guest, he can perform filter on the results.
	        The filter can be done by prices range, product rank, category, store rank.

### Actors: Guest.

### Preconditions: 
1. UC no. 2.5.1 has been done successfully on a product with multiple results.

### Postconditions:
1. The proper products in the results list are displayed according to the filtering choice selected by the Guest.

### Parameters: filterType*= the type of filter, filter value* = the input constraint of the user.

### Actions:
1. If the Guest choose to filter products by prices range as filterType:
	1. The system ask for the requested range.
	2. The Guest fills a range.
	3. The system returns the products which their price stands inside the requested range.
2. If the Guest ask for filtering products by product rank as filterType:
	1. The system asks for the requested rank.
	2. The Guest choose a rank.
	3. The system returns products which their rank fits the chosen rank.
3. If the Guest ask for filtering products by category:
	1. The system asks for the requested category.
	2. The Guest choose a category.
	3. The system returns products which their category fits the chosen one.
4. If the  Guest ask for filtering products by store rank:
	1. The system asks for the requested rank.
	2. The Guest choose a rank.
	3. The system returns products which belongs to a store with a rank that fits the chosen rank.



![](https://user-images.githubusercontent.com/37221013/77194560-dfec8c80-6ae8-11ea-8006-bf0fcf2a07d3.png)

### System sequence diagram
![](https://plantuml-server.kkeisuke.app/png/dP6z2i903CVtF4L6XVO57AGuw2egxcSlXKAQAtU9qBUtz5gA3e8kIGZv_VDL9NLHhMDmfa6iUr04LslxT4fuCaeAayLoZzSXANKxR5fMYeTXauFRq5EHmxjZewAFmLkjQRigPHIoUzSIVvnOykUP-raNmR5Y4qmypaNOoZpdPiLmgI_72QQrbcNMvXTAnWh4YL32lwfYp43YmTFd3RvcygsX6j7nAIy0.png)
## Use Case 2.6: Guest save products in ShoppingBag

### Description: A guest can add products to a bag at a certain visit in a store.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.
2. UC 2.5.1 has been done successfully.

### Postconditions:
1. The selected product added successfully into the ShoppingBag* of the visited store and to shoppingCart* as well.

### Parameters: productsList[i]
		0<i<amount of products in the list.

### Actions:
1. The Guest click on productsList[i] one of the products displayed as result of UC 2.5.1.
2. The system navigates to the product page.
3. The Guest add the product into the shopping bag.
4. If the product is available in the store’s stock:
	1.  The system saves the product inside the bag of the store that attributed to this product.
	2.  The system saves the product inside the user Shopping Cart*.
	3.  The system shows a message says it saved the product successfully in the bag.
5. If the product is not available in the store’s stock:
	1.  The system displays a message says the product is not available in stock of the store. 

![](https://user-images.githubusercontent.com/37221013/77194745-29d57280-6ae9-11ea-874c-df79c686d35b.png)

*see glossary of terms.

### System sequence diagram: 
![](https://plantuml-server.kkeisuke.app/png/ZPB1IWCn48RlUOhnreBs8FIoe1HBaOA7GlKa7a8osuPkavYPBFRjdUu6hRRYGaY6V_9_aqao8zQ9yxvHKLPdNDIUuJ4ZiVeXhG_4k5SgOGsXnTJlkUxbYl0zepS8eOQNEVWmWTl9L6d3hjMC1TZDD_U5LO6szZaywCqefc2pONfonA_kRQm0lgobC9JWnEveyI66fLzpCBlgpcpHx9RrgeSLUHZRuhcc6uPY1kU1ZZIHBno4T8jIRXjYT7xpHqF3olx3dikB38KNbB2wUw-0KqPrgLDi2E5gzBlP7dpIyJUgrcBfqkSyXTvAwZXc4ihV-WG0.png)
## Use Case 2.7: Guest watch and edit his Shopping Cart

### Description: A guest should be able to watch and edit his Shopping Cart.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.
2. The Shopping Cart is not empty.

### Postconditions:
1. The removed product is no longer in the Shopping Cart and in the Purchases Basket of the store it belongs to.

### Parameters: None.

### Actions:
1. The Guest ask to enter the Shopping Cart.
2. The system returns a list of the products in the cart.
3. The Guest ask to remove one of the products from the Shopping Cart.
4. The product above is no longer appears in the shopping cart.
5. Proper message about the operation displayed by the system.



![](https://user-images.githubusercontent.com/37221013/77194840-55f0f380-6ae9-11ea-8215-7fb196fc2ff1.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/TP2z2iCm38HtFuN6PCWBU2Y13gLpnjB1sA8rr3zOSg1lNzMOGX8AnXRoVNTmCx4fNCDBPNczzTb4Xaj5OhLPBMzY34ePoturZ5tJxkdKlpLWP2pBC-Niu-Ci_30gW1_KNQ0Fav3DGKCkoLNBT8rVIXGEZvGSW7ramP1M7BO6DtyVctflSWYcQYqIQIc2A_qBdZ4wQUa3.png)

## UC 2.8: Guest purchase products

## UC 2.8.1 Purchase Type Buying

### Description: A Guest buys products based on purchase type.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully.
2. There is a product which is available for buying in each purchase type:
	- immediate purchase.
	- public purchase.
	- lottery purchase.
3. UC 2.5.1 is done successfully for a product which stands in condition no. 2.

### Postconditions:
1. The purchase is done successfully by the Guest.

### Parameters:  payment details

### Actions:
1. If the Guest choose to buy a product  in immediate purchase type from the list displayed as result of UC 2.5.1:
	1.  The system ask the Guest for entering payment details.
	2. The Guest types payment details and confirms the purchase.
	3.  The system create and saves a receipt of the purchase.
	4. The system display a message about successful purchase on screen.
2. If the Guest choose to buy a product  in public purchase type from the list displayed as result of UC 2.5.1:
	1. The system displays the current lead price for this purchase.
	2. The Guest offers the highest price:
	3. If time of public purchase passed and it’s still the highest price:
		1. The system saves a proper receipt.
		2. The system display a message about the winner.
	4. If time passed and it’s not the highest price anymore:
		1. None	.

3. If the Guest ask to buy a product  in lottery purchase type from the list displayed as result of UC 2.5.1:
1. The system ask the Guest for payment details and a valid value as price which consist his chance to win.
2. The Guest fills in the required information.
3. If the Guest ruffled as a winner by the system:
	1. A proper receipt with the purchase details and Guest details are saved in the system.
	2. The Guest receive a winning message from the system. 


![](https://user-images.githubusercontent.com/37221013/77194960-8cc70980-6ae9-11ea-9927-dbe3a8dc4ff3.png)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/jPGzQyCm48Pt_Ohh4X98CXIw65m2RUdI8VHhLwLpB91bLJgb-DzN_YXsQhiXGnSVtDtxwjM3yCuJTnGApMoiIYZB3S5ZG4yddPVA4nQCESoWFA9hLzPjE_7u6T08X3A3jpimvHQkjpUC2r97JjZvDL_Ot7Pc2TZWHCuzBgqhPH2q_ccyLXRNbbS56hf7uahxLU_MPMdBm4xvTwwLJD9ZNUBcldLOddDYN1DSTN86NNiJhPl82MHH5_iIVoi166gFq6jhg-4rqbGL1KeLHRrpdrauZ9Dd5AZiE6Yq6nqu2kU34EZzJBuctcaW6pwq4d4spYELjvfNJyYbCeUzKmANgsPpxDpUbLI13qQYXCK2JlDlRQsFR81oX5mTyleLrCAfe5Dnpj6P2_OdfVa0DQivVVS4ufAHqrXrIOIk6d0TldM7Fad1XIpJE7cJES1HcAPVfRa87FmJkG6XSvnc44TwuqdBbErYZR-YRm00.png)


## Use Case 2.8.2 Buying under Discount Type 

### Description: A Guest buys products under different types of discount.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully.
2. There are 3 products which are available for buying so each  one of the stands in different discount type from the following:
	- visable discount.
	- conditional discount.
	- hidden discount.
3. UC 2.8.1 is done successfully for the above products in condition no. 2.

### Postconditions:
1. The purchase is done successfully by the Guest.
2. The Guest is charged by the price of the product after the discount and according to the discount type that applicable to the purchased product.

### Parameters: discount type

### Actions:
1. If the Guest choose a product  with visible discount type from the list displayed as result of UC 2.5.1:
	1. The system displays the origin price, the updated value of the product price after the above discount 	type and the end time for the discount type.
	2.The Guest types payment details and confirms the purchase.
	3.  The system create and saves a receipt of the purchase
	4. The system display a message about successful purchase on screen.
2. If The Guest choose to perform a purchase of a product under conditional discount type from the list displayed as result of UC 	2.5.1:
	1. The system displays the origin price, the updated value of the product price after the above discount 	type and the end time for the discount type.
	2. The Guest types payment details and confirms the purchase.
	3.  The system create and saves a receipt of the purchase.
	4. The system display a message about successful purchase on screen.
3. If The Guest choose to buy a product  with hidden discount type from the list displayed as result of UC 	2.5.1:
	1. The Guest types payment details, discount code and confirms the purchase.
	2. The system displays the origin price, the updated value of the product price after the above discount 	type.     
	3. The system create and saves a receipt of the purchase.
	4. The system display a message about successful purchase on screen.

![](https://user-images.githubusercontent.com/37221013/77195128-ce57b480-6ae9-11ea-83d4-57177dd4b51c.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/nPD1IyGm48Nl-HNZhO8Mz2I5oaf5lSlkFIQpEf0cDPaKzj-RRRExMkBYpKEOP7ZpvV52Le6bvzWRCQHAYWPf6PuZ1lxHUTq5nbu8Zrjm8_fPSZMtcu2V4Qr2S5jOTs1T3RVrNNqZf68Q9MCc7eyP9mt3u9sEYcjDGRbekMr72lHcK42MNT_dJGD9D1YvsyoAnpnIPSPb6bbUSOGaocIY0OyAQU27BQC_899Eut8MJS22F-Mi9YPdfJdZiJkf_idd1scDjcHHEOrD2-_81swNEa_UzUk0lZhhxqIXi966T3V3nlq-3LHx-4H8Z_jDaZg_X_KoMItbL7BozwnAQG5CULqilHMvDXeZqEff2R5A9NsMBm00.png)