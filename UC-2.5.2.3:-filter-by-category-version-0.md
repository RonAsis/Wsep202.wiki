# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.2: Guest filter results

### UC 2.5.2.3: filter by category:

### Description: A Guest can filter products search results by their category.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
1. Products are exist in the system and for each there is a related category.
2. The UC 2.5.1 (search products) is done successfully.

### Postconditions:
1. All products in the results list that accepted by UC 2.5.1, which their category is equal to the entered category are remained in the result list and only them.

### Parameters: 
1. _category - The product category to filter by.

### Actions:
1. The User ask to filter products by category.
2. The system indicates that the filter manner is category.
3. The system ask the user to enter category.
4. The Guest enter _category to filter.
5. The system check the validity of the entered category: _category.
6. If there are products their category corresponds to the entered _category in the result list of UC 2.5.1:
   1. The system returns list of the products as above.
7. If there is no such product with a category corresponds the entered _category or the entered _category is not valid:
   1. The system indicate about fail of the filter process.

### Acceptance Tests (positive and negative): 

[UC 2.5.2.3: Guest filter by category acceptance tests.](https://github.com/RonAsis/Wsep202/wiki/UC-2.5.2.3:-Guest-filter-by-category-acceptance-tests)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/VP312i8m38RlUOeS5PmF84o6le0uF4jTCncahRI9iBUtqrL1n4j8ml_bJz8aCL7KCHYLuDLTA8BfPBWR8JobN4q1gossOn9o6-m75egxSPyLrn37nRcRizKj1gkTfELdn8i2C2pO1_KMYsXTiBf-Jm2S0Qoou-HS_CWUPkv8ILc0ED4lkLTc86_1qlSIVplFCw79PFx60m00.png)
