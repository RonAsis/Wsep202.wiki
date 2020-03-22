# UC 7: Charge money

Description: Calling an external system by transferring transaction information to this system and obtaining confirmation that the charging was successful.	

Actors: Buyer, external charging system.

## Preconditions:
1. The buyer need to purchase a product.
2. There is a charging system connected to the treading system.

## Postconditions:
1. The system returns a receipt for the purchased item. 

## Actions:
1. The buyer finds the product that he wants.
2. The buyer clicks on purchase option and enters credit card information.
3. The system receives a purchase request.
4. The system pass the request to the external system.
5. The external system pass the request to the charging system.
6. if the charging system confirms the purchase and sends to the external system the confirmation.
   1. The external system send the confirmation to the trading system.
   2. The trading system creates a receipt and sends it back to the buyer.
7. else
   1. The charging system sends to the external system a rejection message.
   2. The external system sends to the trading system the rejection message.
   3. The trading system sends to buyer the rejection message.  

## Acceptance Tests Ucs (positive and negative)
1. Data: The buyer picked an item to buy-> inserts credit card information.
Expected Result: Success: buyer will get a receipt.

2. Data: The buyer picked an item to buy->inserts incorrect credit card information.
Expected Result: Failure: buyer will get a rejection message.

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/lLBBRW8n3BpdAtBSbU07zb0XLJtqW5GLyG4cyKBKn46EG-7loRBTTbkMbbClUTapOsUyI08iENYb84ka73R82eou0mZgTIgtRj7p1xqw9S7Gw4q-LQwSPjemMYUFmFQPsbX_uVfKrMyTzkaeo0H-XNnm1fT0i0r8qkWTaFNuajdi867rdNAc8SHCCgA-nQHk1Vv9tkBVEU15xp-az3iadR8nc5AR_Q_b3pzl8hME0uYBj2mus69LZtvvo0lmXgzeqEsbci1S6pKg_igwplv69oGxKDOAVMa0cIFFF_knQBmZj7TrSi5EjT2h_GWNxOaIHo-NERt7WKMXAjD-1W00.png)