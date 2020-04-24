# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.1: Guest search products

### UC 2.5.1.2: Guest search products by category:


### Description: A guest search products by category.

### Actors: User.

### Preconditions: 
1. There is at least one category saved in the system and related to some product.

### Postconditions:
None.

### Parameters: 
1. _category - a category the user requested to search by

### Actions:
1. The User ask to search products by category.
2. The system indicates that the search manner is category.
3. The system ask the user to enter a product category.
4. The User enter _category to search.
5. The system validates the category entered: _category.
6. If there is a product with the category _category in the system:
   1. The system returns list of the products related to the above category.
7. If there is no such related products to the entered category:
   1. The system shows an indication about fail of the search.

### Acceptance Tests (positive and negative):
[UC 2.5.1.2: Guest search products by category acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.5.1.2:-Guest-search-products-by-category-acceptance-tests)



### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP3F2i8m3CRlVOeSzR0Ns466NZq8uab4Qfjfe6j7cmfzUpFMAGml8Nz-tvUGBh6Ed0UdbCuSV1uU6DKeFJ8qQizmIQl6kIJ6GNZ3zDQCCw6csEpgj8M4EfhNlXo4U8PODdTJi-rFMQsqO-X3zXR666ms316Tp2rmW4K6eOUlXuAgRMJbjBbTfEb8YTlJN5nl2br2-8FtcXoGjoIM5BmG5jTteRUgao3l-G00.png)