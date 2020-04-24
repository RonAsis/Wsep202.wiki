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
1. The system saved a receipt about the purchase with proper deal details.
2. The shopping cart is empty.

### Parameters: 
1. paymentDetails - at a purchase, the user gives debit details to charge.
2. cartList - a list that contains all the products that the user wish to buy.
3. BillingAddress - the address information of the user where to deliver the purchased product.

### Actions:
1. The user ask to perform immediate purchase.
2. The system asks the user to give paymentDetails, BillingAddress, cartlist.
3. The system apply validations of purchase and discount policies on the user authentication details and on the products in the cartList (see applying discount policy  in UC no. 2.8.2).
4. The system checks the quantity for each product in cartList is in stock of it's store.
   1. If all of the products are in stock:
      1. The system request from ChargeSystem to charge the user by the price of the products in stock.
      2. If charge succeeded:
         1. The system requests from the SupplySystem to ship the purchased.
         2. If the request for delivery accepted:
            1. The system saves a receipt with the proper charged price for each product in the cartList.
            2. The system clears the cart of the user from products (removes).
            3. The system returns the receipt to the user.
         3. If the request denied:
            1. The system request from the ChargeSystem to cancel the charge.
            2. The system let the user know the shipping couldn't be done.
            3. All failed to deliver products stays in the shopping cart.
      3. If the charge refused:
         1. The system let the user know the charge couldn't be done.
         2. All failed to deliver products stays in the shopping cart and not appears in the receipts.
   2. If at least one of the requested products is not in stock at the requested amount:
      1. The system let the user know about it and continue to check for availability of the other products. 

### Acceptance Tests UC (positive and negative):
[UC 2.8.1.1: Immediate purchase acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.8.1.1:-Immediate-purchase-acceptance-tests)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/ZLFBRi8m4BpxA_O84Y2rbqevL4ZqWjGRuWECim6hZktQQwJyVTT9o0Een2dopkpCUDVPHfA1Kcs4a8cSJVK9W_1SqqfxQGcEyQvmQ29XFIljBZASyGbmIDwRfWU4LAIlah3J35Y1ks9eJwkEKy1n1zPju7tpiNaRAJTKPZdmph01naNAdJwuCYcAIo6oqlfpO9zIiwzhB3LxccQXEDYtZhJYcrxGSaX9sjal9AbDN7dPr5pjZyinxH3V44XZG5k8vDIFW1vYo-a42b3jQJIybmOOn6UZupfxpDaW0y9L6bqo33F-UdBNpX9YKWgnn8uyn9lkeO1uqNxnV0YtoCksVnp1T8yjmZcp30JyJHXvCEphgVU5MSCqvgnd7dQ8o_Iyo89v2hMd5aKJiQUz9bxnVVvLpaolxNdAGfk_sGTUcVIayp5tnI-pLMFDFlb315SZk0fu2t1xmkskhQFnYR40WDZoX__HFm00.svg)