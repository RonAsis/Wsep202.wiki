# UC 7: Charge money

Description: Calling an external system by transferring transaction information to this system and obtaining confirmation that the charging was successful.	

Actors: Buyer, external charging system.

## Preconditions:
1. The buyer need to purchase a product.
2. There is a charging system connected to the treading system.

## Postconditions:
1. The system returns a receipt for the purchased item. 

## MSS:
1. The buyer enters the system.
2. The buyer finds the product that he wants.
3. The buyer clicks on purchase option and enters credit card information.
4. The system receives a purchase request.
5. The system pass the request to the external system.
6. The external system pass the request to the charging system.
7. The charging system confirms the purchase and sends to the external system the confirmation.
8. The external system send the confirmation to the trading system.
9. The trading system creates a receipt and sends it back to the buyer.

## Alternative Scenarios:

7.a. The purchase was declined.

7.b. The charging system sends to the external system a rejection message.

7.c. The external system sends to the trading system the rejection message.

7.d. The trading system sends to buyer the rejection message.

## Acceptance Tests Ucs (positive and negative)
1. Data: The buyer picked an item to buy-> inserts credit card information.
Expected Result: Success: buyer will get a receipt.

## 2. Data: The buyer picked an item to buy->inserts incorrect credit card information.
Expected Result: Failure: buyer will get a rejection message.

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/bPF1JiCm38RlVWg_m5wW1pI1E78QBs0Ihmjgqc8d5Njxt4b0CyYgvHB5yMz_ZfszPf9SuW109O-fn3SMWCToPi7T0xuA-P3wmrapnmuvPRFhvGJaSfWfS-tKr2gJk1CUHq5A6CnckyUfc9MK0Q0IB16UForTek70CWV7BvIeZyRGuKIgFr8K_YYi-PUe9OJMXMLxEf7q_4sxaM3j3Ei3xeoxCdGuqn2ygTR5qf1HYtEiUgM_LRORqp58f1p613mO6OkCSaS4uNTsYnoZfQQUWPC7p_zNLc7UUBlhNhSuxmYn2ThiSGNzPwOkuxbCeysUiECmvJLXotyJf_u4jlRcO1_h2m00.png)