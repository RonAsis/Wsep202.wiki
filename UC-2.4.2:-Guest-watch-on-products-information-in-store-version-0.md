# Guest Buyer use case

## UC 2.4: Guest information watch

### UC 2.4.2: Guest watch on stores information

### Description: A Guest can watch on products information in stores.

### Actors: User.

### Precondition:
1. The user is a Guest in the system.
2. There are stores in the Trading system.
3. There are products in the stores.
3. UC 2.4.1 ran successfully and the store's info is displayed.

### Postconditions:
1. The information of the selected product is displayed by the system.

### Parameters: 
1. selectedProduct - the product in a certain store which the user selected to watch on its information.

### Action:
1. The user ask to watch on the store's products information.
2. The system ask the user to select a product to watch on it's details from a list contains the store's products.
3. The user enter the requested selectedProduct.
4. The system validates the inserted selectedProduct.
5. If the selectedProduct is exist:
   1. The system returns selectedProduct's information.
6. If the selectedProduct is not exist in the system:
   1. The system indicates that the the proccess for watching of selectedProduct's information failed.

### Acceptance Tests UC (positive and negative):

![At2 4 2](https://user-images.githubusercontent.com/37221013/77661999-fd57a580-6f83-11ea-84aa-f258579e538d.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP51Yy8m48NlyolcvWfQSF7KWmYUX8KLnDEoXp6POY1DIZBjhl_UQ5E5riiCFDvxty1ier2GjhO0r8ftRNtc04tIZ38DES5J70d7QnIk0G9Nw3iE3yUYLqiyxT3v0Z-BTR42Kc8w4kvBxcEvmS7vHw8kt-uGl6wLn8_8bfMmFeeFF7zbCwzVorHmxocnoRal4wNC9J-_e7aSVClDWRsh_1ESjIcQhE1W6hZ8_maykMhKDOje4WBOHWR4iRiYOvD16qLYl4kEwVdiD6pJI3-w0G00.png)
