# Constraints

## constraints from version 0

https://github.com/RonAsis/Wsep202/wiki/Constraints-Correctness-Version-0

## constraints from version 1

## 10\. At any given moment, there is a non-negative inventory of every product that exists in the system
Scenarios to prove it:
###  a. Add new product to existing store
   1. A store owner addes a new product to his store
   2. The system checks if the given amount is above 0 
   3. if the true
      1. Create new product in system and save in store
      2. The system returns a confirmation message
   4. else
      
      2. The system returns an error message

input: product details.
output: a confirmation or an error message.

###  b. Purchase product
   1. A user aks the system to purchase his cart
   2. The system checks all the products if the store has the requierd amount of the product
   3. if true
      1. The system charges the user for his products
      2. The system updates the store stock
      3. The system deletes the products from the cart
      4. The system returns receipts for all the products the user bought
   4. else
      1. The system the products will stay in the cart

input: products cart.
output: receipts or nothing.



* A product can't exists with out a store
