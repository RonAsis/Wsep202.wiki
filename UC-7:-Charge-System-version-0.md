# UC 7: Charge money

Description: Calling an external system by transferring transaction information to this system and obtaining confirmation that the charging was successful.	

## Actors: user, external charging system

## Preconditions:
1. There is a charging system connected to the treading system.
2. UC no. 2.7.1 ran successfully.

## Postconditions:
1. The user charged by the total purchase price. 

### Parameters: 
1. paymentDetails - at a purchase, the user gives debit details to charge.
2. cartList - a list that contains all the products that the user wish to buy.
3. BillingAddress - the address information of the user where to deliver the purchased product.

## Actions:
1. The user ask to purchase his shopping cart with his paymentDetails and BillingDetails.
2. The system ask the Charge system to charge the user by the products in the cart.
3. The ChargeSystem charge the user by the total purchase price.
4. The ChargeSystem tells the tradingSystem which purchases were succeeded.



## Acceptance Tests Ucs (positive and negative)
1. Data: The user picked an item to buy-> inserts credit card information.
Expected Result: Success: user will get a receipt.

2. Data: The user picked an item to buy->inserts incorrect credit card information.
Expected Result: Failure: user will get a rejection message.

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/lLBBRW8n3BpdAtBSbU07zb0XLJtqW5GLyG4cyKBKn46EG-7loRBTTbkMbbClUTapOsUyI08iENYb84ka73R82eou0mZgTIgtRj7p1xqw9S7Gw4q-LQwSPjemMYUFmFQPsbX_uVfKrMyTzkaeo0H-XNnm1fT0i0r8qkWTaFNuajdi867rdNAc8SHCCgA-nQHk1Vv9tkBVEU15xp-az3iadR8nc5AR_Q_b3pzl8hME0uYBj2mus69LZtvvo0lmXgzeqEsbci1S6pKg_igwplv69oGxKDOAVMa0cIFFF_knQBmZj7TrSi5EjT2h_GWNxOaIHo-NERt7WKMXAjD-1W00.png)