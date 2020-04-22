# Use cases: seller store owner.

## UC 4.1.2: managing store’s products - removing products.

### Description:

A store owner manages the store's products. A store owner can add and remove products, and edit their details.

### Actor:

User.

### Pre-conditions:

The User is a seller store owner in the system.

### Parameters:

1\. The User.

2\. The store.

3\. The product.

### Post-conditions:

The products that the User chose to remove from his store, are not in the store’s products.

### Actions:

1\. The User chooses to manage his store’s products.

2\. The User chooses to remove products from his store.

3\. The User chooses the products that he wants to remove from his store.

4\. The system removes the chosen products from the store’s products.

5\. If there was a problem removing the products from the store:

1. The system returns an error message to the User.

6\. Else:

1. The system returns a confirmation message to the User.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-27 01-24-01](https://user-images.githubusercontent.com/37842801/77705981-cf954f80-6fc9-11ea-8c31-d4ebf54f58ed.png)

### System sequence diagram:
![a](https://user-images.githubusercontent.com/37842801/77709803-41c35f80-6fdd-11ea-8e39-450f4b59c3ae.jpg)
