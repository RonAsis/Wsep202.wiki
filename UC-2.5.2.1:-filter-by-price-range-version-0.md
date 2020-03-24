# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.2: Guest filter results

### UC 2.5.2.1: filter by price range

### Description: A Guest can filter products search results by price range.

### Actors: Guest.

### Preconditions: 
1. Products are exist in the system and for each there is a related price.
2. The UC 2.5.1 (search products) is done successfully.

### Postconditions:
1. All products in the results list that accepted by UC 2.5.1, which their price stands in between the entered price range, are displayed and only them.

### Parameters: min,max - The minimal and maximal thresholds respectively, for the price range filter.

### Actions:
1. The Guest ask to filter products by price range.
2. The system indicates that the filter manner is price range.
3. The system ask the Guest to enter min and max values for the range.
4. The Guest enter min and max to filter.
5. The system check the validity of the entered entered: min, max.
6. If there are products their price corresponds to the entered range in the system:
   1. The system returns list of the products as above.
7. If there is no such product with a price inside entered range or the entered range is not valid:
   1. The system shows an indication about fail of the filter.



### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP312i8m38RlVOeSzR0Ns466Lpq8uab4OfjXS6j7aofxUplM8Gml8VdpVqb88ufHKzyPWqc3J_s3eXconfO7z0eNMGddKPJwxBVARrIQ7MQArQvqQn32Q9_xyK3Z9qItkR_cPFlZoY3i5DgGl8CX1fUiWWrUaRr0OI2qiF062bVbPTFEUi7aoABrQIwkDqET4FonjyWTi7TiKJdux72qlecyCqqE-J5V.png)