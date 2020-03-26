# Use cases: seller store owner.

## UC 4.1.1: managing store’s products - adding products.

Description:

A store owner manages the store's products. A store owner can add and
remove products, and edit their details.

Actor:

User.

Pre-conditions:

The User is a seller store owner in the system.

Parameters:

None.

Post-conditions:

If the User chose to add products to his store, those products are in
the store’s products.

If the User chose to remove products from his store, those products are
no longer in the store’s products.

If the User chose to edit a product’s details, that product will have
the new details.

Actions:

1\. The User choose to manage his store’s products.

2\. The system presents 3 options: “add products” or “remove products” or
“edit product’s details”

3\. If the User selects “add products”:\
1. The User chooses the products that he wants to add to his store.

2\. The system adds the chosen products to the store’s products.

3\. If there was a problem adding the products to the store:\
1. The system returns an error message to the User.

4\. Else:

1\. The system returns a confirmation message to the User.