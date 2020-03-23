# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.1: Guest search products

### UC 2.5.1.3: Guest search product by keyword

### Description: A guest search products by a keyword.

### Actors: Guest.

### Preconditions: 
1. There is at least one saved keyword in the system and it is related to some product.

### Postconditions:
1. Products which contains the entered keyword are displayed.

### Parameters: _keyword - a keyword the user requested to search by

### Actions:
1. The Guest ask to search products by keyword.
2. The system indicates that the search manner is keyword.
3. The system ask the Guest to enter a product keyword.
4. The Guest enter _keyword to search.
5. The system validates the keyword entered: _keyword.
6. If there is a product with the keyword _keyword in the system:
   1. The system returns list of the products related to the above keyword.
7. If there is no such related products to the entered keyword:
   1. The system shows an indication about fail of the search.

![AT2 5 1 3](https://user-images.githubusercontent.com/37221013/77365346-a1600780-6d5e-11ea-992e-0c68a27718dc.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP312i8m38RlVOeSzR0Ns466Lpq8uab4OfjXS6j7aofxUplM8Gml8VdpVqb88ufHKzyPWqc3J_s3eXconfO7z0eNMGddKPJwxBVARrIQ7MQArQvqQn32Q9_xyK3Z9qItkR_cPFlZoY3i5DgGl8CX1fUiWWrUaRr0OI2qiF062bVbPTFEUi7aoABrQIwkDqET4FonjyWTi7TiKJdux72qlecyCqqE-J5V.png)