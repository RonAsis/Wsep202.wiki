# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.1: Guest search products

### UC 2.5.1.3: Guest search product by keyword

### Description: A guest search products by a keyword.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
2. There is at least one saved keyword in the system and it is related to some product.

### Postconditions:
None.

### Parameters:
1.  _keyword - a keyword the user requested to search by

### Actions:
1. The User ask to search products by keyword.
2. The system indicates that the search manner is keyword.
3. The system ask the user to enter a product keyword.
4. The user enter _keyword to search.
5. The system validates the keyword entered: _keyword.
6. If there is a product with the keyword _keyword in the system:
   1. The system returns list of the products related to the above keyword.
7. If there is no such related products to the entered keyword:
   1. The system  indicate about fail of the search.

### Acceptance Tests UC (positive and negative):
[UC 2.5.1.3: Guest search product by keyword acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.5.1.3:-Guest-search-product-by-keyword-acceptance-tests)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP312i8m38RlVOeSzR0Ns466Lpq8uab4OfjXS6j7aofxUplM8Gml8VdpVqb88ufHKzyPWqc3J_s3eXconfO7z0eNMGddKPJwxBVARrIQ7MQArQvqQn32Q9_xyK3Z9qItkR_cPFlZoY3i5DgGl8CX1fUiWWrUaRr0OI2qiF062bVbPTFEUi7aoABrQIwkDqET4FonjyWTi7TiKJdux72qlecyCqqE-J5V.png)