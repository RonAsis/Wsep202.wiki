# Supplying products

## UC 8: Supplying products

### Description:

Calling an external system by transferring the package and customer
information to this system and receiving confirmation that the request
for delivery has been received.

### Actor:

Customer.

### Pre-conditions:



1\. There is a supply system that is connected to the system.

2\. The customer made a purchase.

### Parameters:

Package details and the buyer’s details.

### Post-conditions:

None.

### Actions:

1\. The system transfers the package details and the customer’s details
to the external supply system.

2\. The external system handles the delivery request.

3\. If a problem accrued while handling the delivery request:

1. The system receives an error.

4\. Else:

1. The system receives a confirmation that the request for delivery has
been received.

### Acceptance Tests:
1. Data: The user picked an item to buy-> The user inserts his billing address' information.
Expected Result: Success: user will get a receipt.

2. Data: The user picked an item to buy-> The user inserts an incorrect billing address' information.
Expected Result: Failure: user will get a rejection message.

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/VP71JWGX38RlF0N7dMJr0JoOTJCUl1dN5wZGp3GoWBHimjlBkiFAUF12ml_t_zh2WGMIvCKfC1AIDe7h3PEALIP34RpeKs71PIlb65rPZHgbCmZ-fc_AMg6Qe-yUL-r1nvpC38ox2EOJ9Xmj2f3ZlJwIS-Id9siJCW_gckYpCtYBxhKH6dwlEImeSms_XuzSXcwIVk8EsCaDEwAZCwRoXbyPMMxq-mbbR3DsZOwvT5RjwUI7TDbXPJod59BIctRzFdZnNxmb0qB1xmQ5Zl4lvPIDgG_o3uUl5LkIj-fGZ_hBtm00.svg)