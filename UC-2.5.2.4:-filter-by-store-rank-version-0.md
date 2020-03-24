# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.2: Guest filter results

### UC 2.5.2.4: filter by store rank:

### Description: A Guest can filter products search results by store rank.

### Actors: Guest.

### Preconditions: 
1. Products are exist in the system and for each there is a related store with rank in the system.
2. The UC 2.5.1 (search products) is done successfully.

### Postconditions:
1. All products in the results list that accepted by UC 2.5.1, which their related store's rank is equal to the entered rank are displayed and only them.

### Parameters:
 rank - The store rank that the user entered to filter products by.

### Actions:
1. The Guest ask to filter products by store rank.
2. The system indicates that the filter manner is store's rank.
3. The system ask the Guest to enter rank value.
4. The Guest enter rank to filter.
5. The system check the validity of the entered: rank.
6. If there are products that their store's rank corresponds to the entered rank in the result list of UC 2.5.1:
   1. The system returns list of the products as above.
7. If there is no such products or the entered rank is not valid:
   1. The system shows an indication about fail of the filter process.

### Acceptance Tests (positive and negative): 

![AT2 5 2 4](https://user-images.githubusercontent.com/37221013/77407667-3266cb00-6dbf-11ea-9b36-648d5f602364.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/VP1H2i9034J_SufyAjWUGAWKJo0L3x1sKoYckx99XDxUNMqHHFmPI9Z7PDAAkgGsCJZJ66owKWBNw_XmIdYHF1N1we3dMPIcFGuZAwNZVDQOg7FXjabPTlSKlVKgsm_-9W0SAmxHWiVLL4k1wm8sJL70nOrLZYgHQn3vqm9r9COAn4A_xC6OWO87JzyN_Dsy-a6RoVo69m00.png)