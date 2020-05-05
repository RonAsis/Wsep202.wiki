# Use cases: seller store owner.

## UC 4.1.3: managing store’s products - editing a product's detail.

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

The product that the User chose to edit the detail of, will have the new detail.

### Actions:

1\. The User chooses to manage his store’s products.

2\. The User chooses to edit a product’s detail.

3\. The User chooses a product from his store that he wants to edit the details of.

4\. The User chooses the detail that he wants to change.

5\. The User enters the new detail.

6\. The system changes the detail of the chosen product.

7\. If there was a problem changing the detail of the product:

1. The system returns an error message to the User.

8\. Else:

1. The system returns a confirmation message to the User. 

### Acceptance Tests:
[UC 4.1.3: managing store’s products: editing a product’s detail, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-4.1.3:-managing-store%E2%80%99s-products:-editing-a-product%E2%80%99s-detail,-acceptance-tests)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77709878-7afbcf80-6fdd-11ea-8000-1dccfc4fea38.jpg)
