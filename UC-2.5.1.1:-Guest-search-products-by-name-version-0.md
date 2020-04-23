# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

## UC 2.5.1: Guest search products

## UC 2.5.1.1: Guest search products by name:

### Description: A guest search products by name.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.

### Postconditions:
None.

### Parameters: _name - a name the user requested to search by

### Actions:
1. The User ask to search products by name.
2. The system indicates that the search manner is name.
3. The system ask the User to enter a product name.
4. The User enter _name to search.
5. The system validates the name entered: _name.
6. If there is a product with the name _name in the system:
   1. The system returns list of the products with the above name.
7. If there is no such product with _name as name:
   1. The system shows an indication about fail of the search.

### Acceptance Tests (positive and negative):

[UC 2.5.1.1: Guest search products by name acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.5.1.1:-Guest-search-products-by-name-acceptance-tests)



### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP1D2i9038NtSueiTT4BT275jOWWhaGapgGqC3-boIYzlLDR4OgR1qc-bnVIYEAWENXZC6kAEJneC7tfiUKUey95LetpA4gXy5RvYKepOIQjTikq1Y4SRBSVZnXeSuz5jp_7iWAzGfjoTD0FoMMhy6BjO8BXOm6E83CBYwag6LDK_VN8WKNhqrnSRuQy4Fp1MsHVzZcsg9nY8Hoj3wBeJ5Ea_ECD.png)