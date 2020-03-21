
***
# Use cases: seller store owner.

## UC 4.1: managing store’s products.

### Description: 
A store owner manages the store's products. A store owner
can add and remove products, and edit their details.

### Actor: 
SellerStoreOwner.

### Pre-conditions:

1\. The system started up successfully.

2\. The current user is logged to the system as a SellerStoreOwner.

3\. The SellerStoreOwner chose to manage his store’s products.

### Parameters: 
None.

### Post-conditions:

If the owner chose to add products to his store, those products are in
the store’s products.

If the owner chose to remove products from his store, those products are
no longer in the store’s products.

If the owner chose to edit a product’s details, that product will have
the new details.

### Actions:

1\. The system presents 3 options: “add products” or “remove products” or
“edit product’s details”

2\. If the owner selects “add products”:
1. The owner chooses the products that he wants to add to his store.

2. The system adds the chosen products to the store’s products.

3. If there was a problem adding the products to the store:
   1. The system displays an error message on screen.

4. Else:

   1. The system displays a confirmation message on screen.

3\. If the owner selects “remove products”:
1. The owner chooses the products that he wants to remove from his
store.

2. The system removes the chosen products from the store’s products.

3. If there was a problem removing the products from the store:
   1. The system displays an error message on screen.

4. Else:

   1. The system displays a confirmation message on screen.

4\. If the owner selects “edit product’s details”:
1. The owner chooses a product from his store that he wants to edit the
details of.
2. The owner chooses the detail that he wants to change.
3. The owner enters the new detail.

4. The system changes the detail of the chosen product.

5. If there was a problem changing the detail of the product:
   1. The system displays an error message on screen.

6. Else:

   1. The system displays a confirmation message on screen.

### Acceptance Tests Ucs (positive and negative):
![Screenshot from 2020-03-21 19-44-02](https://user-images.githubusercontent.com/37842801/77232911-7d5cc480-6bac-11ea-8361-7029860b0789.png)

### System sequence diagram:

![uc1](https://user-images.githubusercontent.com/37842801/77237114-f28cc180-6bcd-11ea-8093-be3c0d03bce7.jpg)
