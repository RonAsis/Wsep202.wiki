# Use cases: seller store owner.

## UC 4.1.1: managing store’s products - adding products.

### Description:

A store owner manages the store's products. A store owner can add and remove products, and edit their details.

### Actor:

User.

### Pre-conditions:

The User is a seller store owner in the system.

### Parameters:

1\. The User.

2\. The store.

3\. The product details.

### Post-conditions:

The products that the User chose to add are in the store’s products. 

### Actions:

1\. The User chooses to manage his store’s products.

2\. The User chooses to add products to his store.

3\. The User chooses the products that he wants to add to his store.

4\. The system adds the chosen products to the store’s products.

5\. If there was a problem adding the products to the store:

1. The system returns an error message to the User.

6\. Else:

1. The system returns a confirmation message to the User.

### Acceptance Tests:
[UC 4.1.1: managing store’s products: adding products, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.1.1:-managing-store%E2%80%99s-products:-adding-products,-acceptance-tests)
![Screenshot from 2020-03-27 01-13-29](https://user-images.githubusercontent.com/37842801/77705405-416c9980-6fc8-11ea-8e75-459929e8ec45.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77709720-045ed200-6fdd-11ea-958d-f6e42b0e5819.jpg)
