# Guest Buyer use case

## UC 2.8: Guest purchase products

### UC 2.8.1 Purchase type buying

### UC 2.8.1.1: Immediate purchase

### Description: A user can purchase a product immediately by giving its price.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
2. UC no. 2.7.1 ran successfully.
3. The immediate purchase is defined in the purchase policy of the stores which the products in the cart belongs to.

### Postconditions:
1. The system saved a receipt about the purchase with proper deal details*.

### Parameters: 
1. paymentDetails - at a purchase, the user gives debit details to charge.
2. quantity - the amount related for a product in the cart the user wish to buy.
3. cartList - a list that contains all the products that the user wish to buy.
4. AuthenticationDetails.

### Actions:
1. The user ask to perform immediate purchase.
2. The system asks the user to give paymentDetails, authenticationDetails.
3. The system apply validations of purchase and discount policies on the user authentication details and on the products in the cartList (see applying discount policy of type visible discount in UC no. 2.8.2.1).
4. The system checks the quantityfor each product in cartList is in stock of it's store.
5. If all of the products are in stock:
   1. The system request from ChargeSystem to charge the user by the products price.
   2. If charge succeeded:
      1. The system requests from the SupplySystem to ship the purchased.
      2. If the request accepted:
         1. The system saves a receipt with the proper charged price for each product in the cartList.
         2. The system returns the receipt to the user.
         3. The system clears the cart of the user from products (removes).
      3. If the request denied:
         1. The system let the user know the shipping couldn't be done.
   3. If the charge refused:
      1. The system let the user know the charge couldn't be done.
6. If at least one of the requested products is not in stock at the requested amount:
   1. The system let the user know about it. 

### Acceptance Tests UC (positive and negative):

![AT2 8 1 1](https://user-images.githubusercontent.com/37221013/77632116-3711b780-6f56-11ea-8a66-58fc79e1db3e.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/ZLFBRi8m4BpxA_O8Ka1gBvLog93efL9lY0ympW9M7TlOQwJyVTT9o0Een2dopkpCUDVPH9A1Kcs4a8cSJVK1W_1SqqfxQGdsyQwmQo9XFIjjppASy0cmIzwRfWU4LAIlah3J37W4TyNGdegEKy9-2zQjuNtziNuRAJTKPZdmph01naNAdJwuAYcAIo6oqkfpO1zIyrtNM6dsDCr2SR0V7QdWcvxHSaX9sjal9AbDB2w94sjg2Y-Rck6-lXnZ3_Sm1D8Oq1OYEVKhe8VOUpgA4bHx6ftlfG46yTaCkSuUSpR8W72LHbSCmuo_cbowiuIOb4Aii2CFyQOBAI6UjLyydyOjyhBj7qSmNMYBSCui0m4l2ICFXdqzzRumQvZ6dFNCmmvncPutMZ9FeVRKecWYzhJNn8zydt-LCzDhUvgoqEPlze5N9ZtfVCnzv2VQgh5cd_mXWgiHt15u2t1xo-skhQFnYR40WDZmXt_MFm00.svg)

