### Description:
Consists of a discount percentage and a discount duration. During this period the price of the product is shown to buyers after a discount, in addition to the buyers also see the original price and the discount date.

### Actor:
User, Product, Store

### Parameters:

1\. The User.

2\. List of Products.

3\. Percentage of Discount.

4\. End Date.

5\. The Store.


# Add New Policy

### Post-conditions:
A new discount policy is added to the store

### Actions:

1\. The User chooses to add a new visible policy to his store.

2\. The User chooses the products for this discount.

3\. The User inserts the precentage of discount, end date and condition.

4\. The system creates a new policy.

5\. If the user is not an owner:

1. The system reurns an error message to the user

6\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RP112i9034NtSuei5VG2NKWNkXUg1uWpKGgTISbabDxUJ1KiwYPy_l-yXBHPKRJ4mJaiogd42ub3honmpYRhWEqEkYahnGOmX2CFlPzMnPA4aJOm2eVYDPiYyPGKR-PI2djK4zbWjAxG_cx66-LmK4ZqW776WHUoCBXN-dVbYRkAMbJgTGruJbUMYDfpWaWvstv7GoOW4PQV_g6wds8ABj3tTGjd_aDhDNlJ4m00.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing visible policy.

2\. The User inserts the changes.

3\. If the user is not an owner:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RP112i9034NtSuei5VG2BgGBtGlL0yIPM0kTISbaXDxUJ1KiwYPyVZuldpHPKRJ4mM5HJYLUIHnwPO5BDba7RFVGJbafxe12hoSUUZ-jYgqIHjh0A1oArsoAn5DIxCob50we9hBHQ5sf_SECDylXe33EAF1tJ1q5zzhyltVcjd8McTfj1vxJZIMYzfmWKivstD6G2KY4vIT_hEudc88Bz5rjuSnVQ2ncFte2.png)
