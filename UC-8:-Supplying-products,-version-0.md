# Supplying products

## UC 8: Supplying products

### Description:

Calling an external system by transferring the package and customer
information to this system and receiving confirmation that the request
for delivery has been received.

### Actor:

Customer.

### Pre-conditions:

1\. The system started up successfully.

2\. There is a supply system that is connected to the system.

3\. The customer made a purchase.

### Parameters:

Package details and the buyer’s details.

### Post-conditions:

The database doesn’t change.

### Actions:

1\. The system transfers the package details and the customer’s details
to the external supply system.

2\. The external system handles the delivery request.

3\. If a problem accrued while handling the delivery request:

1. The system receives an error.

4\. Else:

1. The system receives a confirmation that the request for delivery has
been received.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-22 01-24-04](https://user-images.githubusercontent.com/37842801/77238832-92514c00-6bdc-11ea-82ee-e69cc45b6371.png)

### System sequence diagram:
![a (1)](https://user-images.githubusercontent.com/37842801/77238897-684c5980-6bdd-11ea-88b8-baa36fd6f699.jpg)
