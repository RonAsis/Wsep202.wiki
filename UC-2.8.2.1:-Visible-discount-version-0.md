# Guest Buyer use case

## UC 2.8: Guest purchase products

### UC 2.8.2 Discount type buying

### UC 2.8.2.1: Visible discount

### Description: A user can purchase a product under visible discount.

### Actors: User.

### Preconditions: 
1. The user is a Guest in the system.
2. UC no. 2.8.1.1 works successfully.
3. The visible discount is defined in the discount policy of the stores which the products in the cart belongs to.

### Postconditions:
1. The system saved a receipt about the purchase with proper deal details*.

### Trigger: UC no 2.8.1.1

### Parameters: 
1. authenticationDetails - the user to apply the visible discount option on.
2. cartList - the products to apply the visible discount on.

### Actions:
1. The system apply validations of discount policy on the user authentication details and on the products in the cartList.
2. The system check the expiration date of the visible discount.
3. If the expiration date has not come:
   1. The system updates the prices of the products in the cartList to their price after the discount. 
   2. The system returns their fixed price after discount, original price and the expiration date of the discount.
4. If the discount time is expired:
   1. The system leave the products price as it was.
5. continue from step no. 4 in actions of UC no. 2.8.1.1.

### Acceptance Tests UC (positive and negative):

![2 8 2 1](https://user-images.githubusercontent.com/37221013/77652317-b911d880-6f76-11ea-9b9f-b732a417efa6.png)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/ZLFBRi8m4BpxA_O8Ka1gBvLog93efL9lY0ympW9M7TlOQwJyVTT9o0Een2dopkpCUDVPH9A1Kcs4a8cSJVK1W_1SqqfxQGdsyQwmQo9XFIjjppASy0cmIzwRfWU4LAIlah3J37W4TyNGdegEKy9-2zQjuNtziNuRAJTKPZdmph01naNAdJwuAYcAIo6oqkfpO1zIyrtNM6dsDCr2SR0V7QdWcvxHSaX9sjal9AbDB2w94sjg2Y-Rck6-lXnZ3_Sm1D8Oq1OYEVKhe8VOUpgA4bHx6ftlfG46yTaCkSuUSpR8W72LHbSCmuo_cbowiuIOb4Aii2CFyQOBAI6UjLyydyOjyhBj7qSmNMYBSCui0m4l2ICFXdqzzRumQvZ6dFNCmmvncPutMZ9FeVRKecWYzhJNn8zydt-LCzDhUvgoqEPlze5N9ZtfVCnzv2VQgh5cd_mXWgiHt15u2t1xo-skhQFnYR40WDZmXt_MFm00.svg)

