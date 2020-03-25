# Guest Buyer use case

## UC 2.8: Guest purchase products

### UC 2.8.1: Guest purchase products immediately under visible discount

### Description: A Guest buys products in immediate purchase under visible discount.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
2. The visible discount is defined in the system discount policy.
3. There is at least one product in the user shopping cart which is attributed to the visible discount.

### Postconditions:

1. The system saves a receipt about the purchase with the proper discount details.
2. The system received confirmation from the charge system for a successful charging of the user for the deal.
3. The system received confirmation from the supply system for the requested for supply.
4. The user has been charged by the fixed price after discount.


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