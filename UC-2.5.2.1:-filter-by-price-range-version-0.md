# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.2: Guest filter results

### UC 2.5.2.1: filter by price range

### Description: A Guest can filter products search results by price range.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
2. Products are exist in the system and for each there is a related price.
3. The UC 2.5.1 (search products) is done successfully.

### Postconditions:
1. All products in the results list that accepted by UC 2.5.1, which their price stands in between the entered price range, are remained inthe list and only them.

### Parameters: 
1. min,max - The minimal and maximal thresholds respectively, for the price range filter.

### Actions:
1. The user ask to filter products by price range.
2. The system indicates that the filter manner is price range.
3. The system ask the user to enter min and max values for the range.
4. The user enter min and max to filter.
5. The system check the validity of the entered entered: min, max.
6. If there are products their price corresponds to the entered range in the system:
   1. The system returns list of the products as above.
7. If there is no such product with a price inside entered range or the entered range is not valid:
   1. The system shows an indication about fail of the filter.


### Acceptance tests:
[UC 2.5.2.1: Guest filter by price range acceptance tests.](https://github.com/RonAsis/Wsep202/wiki/UC-2.5.2.1-Acceptance-Tests-Guest-filter-by-price-range-acceptance-test)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/VP112i9034NtEKMM2jO3k93Y2Kh5bRY8dLG6CbEPISJUtgbM114tWOJt-4dgh9JKWW2P3j72cHDGf_v6odZ8fPiALblSZravRB3tefnsOvDynot52o-2Zwj0z-N7VC4098hzOD7XDGtEEithw-IXZtYSjHFWp6DLSgQyTmgxPjPQpYOAB9b_uT54WAC3nzyx_9qyZuEwcEK73m00.png)