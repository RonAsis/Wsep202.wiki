# For each correctness constraint we’ll show how we will ensure its existence:

[1. At least one system administrator & must be registered](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#1-at-least-one-system-administrator-administrator-must-be-registered-meaning-he-has-been-through-registration-process)\
[2. A store owner or store manager must be registered](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#2-a-store-owner-or-store-manager-must-be-registered)\
[3. Integrity](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#3-integrity)\
[4. An active (non-closed) store must have at least one owner](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#4-an-active-non-closed-store-must-have-at-least-one-owner)\
[5. Types & Policies](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#5-the-store-must-have-the-following)\
[6. Buyer's has a single shopping bag for each store. A buyer's shopping cart contains a collection of all his shopping bags](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#6-the-buyer-has-a-single-shopping-bag-for-each-store-a-buyers-shopping-cart-contains-a-collection-of-all-his-shopping-bags)\
[7. Buyer's shopping cart his exclusive property](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#7-buyers-shopping-cart-guest-or-registered-is-his-exclusive-property-and-is-not-alterable-by-any-other-user)\
[8. Connection to the charging system](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#8-there-needs-to-be-at-least-one-connection-to-the-charging-system)\
[9. Connection to the suppling system](https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0#9-there-needs-to-be-at-least-one-connection-to-the-suppling-system)\

## 1\. At least one system administrator. Administrator must be registered (meaning he has been through registration process):

### a. Checking if there is a system administrator:

scenario to check if there is a system administrator:

1\. A User enters to the trading system.

2\. The system checks if there is an administrator.

3\. If there is an administrator:

1. The system returns a confirmation message to the User.

4\. Else:

1. The system asks the User to sign up as an administrator.

2. The system returns a confirmation message to the User.

Input: no input, the User tries to enter the system.\
Output: the system will return a confirmation message.

### b. Proving that Administrator must go through the registration process:
As shown in 1.a, the system returns a confirmation message iff there is an administrator in the system, which means that there is an administrator saved in the system, meaning that this administrator has been through registration process.

## 2\. A store owner or store manager must be registered:

### a\. Proving that a store owner must be registered:

Scenario to prove that a store owner must be registered:

1\. A User wants to open a new store.

2\. If the User is registered:

1. The system allows him to open the store by asking for the relevant information.

   1. If some of the information was not valid:

      1. The system will return an error message to the User.

   2. Else:

      1. The system will return a confirmation message to the User.

3\. Else:

1. The system will return an error message to the User.

Input: no input, the User tries to open a new store.

Output: a confirmation or an error message.

### b\. Proving that a store manager must be registered:

Scenario to prove that a store manager must be registered:

1\. A User, who is an owner, wants to add a manager to his store.

2\. The owner chooses the User that he wants to add as a manager.

3\. If the chosen User is registered:

1. The system returns a confirmation message to the owner.

4\. Else:

1. The system returns an error message to the owner.

Input: no input, the owner tries to appoint a new manager to his store.

Output: if the chosen User is registered, the output will be a confirmation message.\
Else an error message will be returned to the owner.

## 3\. Integrity:

### We will show scenario b as an example: 
### scenario b - A User cannot successfully complete a purchase without paying the required price for the product:

1\. The User finds the product that he wants to buy.

2\. The User asks to purchase the product.

3\. The User inserts his payment details.

1. If the purchase was successful:

   1. The User receives a receipt with the required price for the product.

2. Else:

   1. The User receives an error message.

Input: the required product and the User’s payment details.

Output: if the purchase was successful, the system returns a receipt.\
Else, the system returns an error message.

## 4\. An active (non-closed) store must have at least one owner:
As shown in the class diagram if there is a Store it has 1..N owners, in particular it has at least one owner.

## 5\. The store must have the following:

### a\. Purchase type and discount type: 
As shown in the class diagram each store has at least one purchase type and at least one discount type.

### b\. Purchase policy and discount policy:
As shown in the class diagram each store has one purchase policy and one discount policy.

## 6\. The buyer has a single shopping bag for each store. A buyer's shopping cart contains a collection of all his shopping bags: 
As shown in the class diagram each User has a shopping cart. The shopping cart contains a collection of 0..N shopping bags. Each shopping bag contains 0..N products from a specific store.

## 7\. Buyer's shopping cart (guest or registered) is his exclusive property and is not alterable by any other user: 
As shown in the class diagram each User has a shopping cart. Each shopping cart is connected to only one user.

## 8\. There needs to be at least one connection to the charging system:
As shown in the class diagram the class TradingSystem holds one ExternalServiceManagement class. The ExternalServiceManagement holds one ChargeSystem.

## 9\. There needs to be at least one connection to the suppling system: 
As shown in the class diagram the class TradingSystem holds one ExternalServiceManagement class. The ExternalServiceManagement holds one SupplySystem.