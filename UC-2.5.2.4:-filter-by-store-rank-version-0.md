# Guest Buyer use case

## UC 2.5: Guest search products and filtering results

### UC 2.5.2: Guest filter results

### UC 2.5.2.4: filter by store rank:

### Description: A Guest can filter products search results by store rank.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
1. Products are exist in the system and for each there is a related store with rank in the system.
2. The UC 2.5.1 (search products) is done successfully.

### Postconditions:
1. All products in the results list that accepted by UC 2.5.1, which their related store's rank is equal to the entered rank are remained in the list and only them.

### Parameters:
 1. rank - The store rank that the user entered to filter products by.

### Actions:
1. The user ask to filter products by store rank.
2. The system indicates that the filter manner is store's rank.
3. The system ask the user to enter rank value.
4. The user enter rank to filter.
5. The system check the validity of the entered: rank.
6. If there are products that their store's rank corresponds to the entered rank in the result list of UC 2.5.1:
   1. The system returns list of the products as above.
7. If there is no such products or the entered rank is not valid:
   1. The system indicates about fail of the filter process.

### Acceptance Tests (positive and negative): 

[UC 2.5.2.4: Guest filter by store rank acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.5.2.4:-Guest-filter-by-store-rank-acceptance-tests)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/VP1H2i9034J_SufyAjWUGAWKJo0L3x1sKoYckx99XDxUNMqHHFmPI9Z7PDAAkgGsCJZJ66owKWBNw_XmIdYHF1N1we3dMPIcFGuZAwNZVDQOg7FXjabPTlSKlVKgsm_-9W0SAmxHWiVLL4k1wm8sJL70nOrLZYgHQn3vqm9r9COAn4A_xC6OWO87JzyN_Dsy-a6RoVo69m00.png)