# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.2: Guest filter results

### UC 2.5.2.2: filter by product rank
### Description: A Guest can filter products search results by product rank.

### Actors: Guest.

### Preconditions: 
1. Products are exist in the system and for each there is a related rank.
2. The UC 2.5.1 (search products) is done successfully.

### Postconditions:
1. All products in the results list that accepted by UC 2.5.1, which their rank is equal to the entered rank are displayed and only them.

### Parameters: rank - The product rank to filter by.

### Actions:
1. The Guest ask to filter products by product rank.
2. The system indicates that the filter manner is product rank.
3. The system ask the Guest to enter rank value.
4. The Guest enter rank to filter.
5. The system check the validity of the entered: rank.
6. If there are products their rank corresponds to the entered rank in the result list of UC 2.5.1:
   1. The system returns list of the products as above.
7. If there is no such product with a rank corresponds the entered rank or the entered rank is not valid:
   1. The system shows an indication about fail of the filter process.

### Acceptance Tests (positive and negative): 

![AT2 5 2 2](https://user-images.githubusercontent.com/37221013/77401233-3b529f00-6db5-11ea-9e20-9b059e9fd817.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/VP1H2i9034J_SufyAbWF85IA9v2A1rYxAHIpMzaaGc_lhcqHHFmPo32JHzA8kgGM69pf62tSA87hT7Ww9RnAdefWTSJB94hXWFt0IkaqdTFehTFMnVicPTazPaEsdmLp1y2nOZzQzBY6zgLIrqK1bnnM6LDmAuJy0f6Mn5Y1MEXNF1epKFJWwPlzrtdV1arkvXUy0000.png)