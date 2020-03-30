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
3. AuthenticationDetails.

### Actions:
1. The user ask to perform immediate purchase.
2. The system asks the user to give paymentDetails, authenticationDetails.
3. The system apply validations of purchase and discount policies on the user authentication details and on the products in the cartList (see applying discount policy  in UC no. 2.8.2).
4. The system checks the quantity for each product in cartList is in stock of it's store.
   1. If all of the products are in stock:
      1. The system request from ChargeSystem to charge the user by the products price.
      2. If charge succeeded:
         1. The system requests from the SupplySystem to ship the purchased.
         2. If the request accepted:
            1. The system saves a receipt with the proper charged price for each product in the cartList.
            2. The system returns the receipt to the user.
            3. The system clears the cart of the user from products (removes).
         3. If the request denied:
            1. The system request from the ChargeSystem to cancel the charge.
            2. The system let the user know the shipping couldn't be done.
      3. If the charge refused:
         1. The system let the user know the charge couldn't be done.
   2. If at least one of the requested products is not in stock at the requested amount:
      1. The system let the user know about it. 

### Acceptance Tests UC (positive and negative):

![AT2 8 1 1](https://user-images.githubusercontent.com/37221013/77632116-3711b780-6f56-11ea-8a66-58fc79e1db3e.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/ZPFFQiCm3CRlVWeTMqWBssMGmoXqby5kfG_WEafhvjYkBHVozbF-9sq7FGLBd_JzB3cxI39GgemGCf6pgJfX49vZMcalBS4ntWKETIIi5g7zHOOpFaaSalUcxXD2Aj8tITZr35Y2ks5eJrcdoU6u1-ksyBxzsBu9qQGsdp0aJwd-hYeiD3SnzKgnqu-Eb37w1IsxIjBEVY59RM9sJOoWgSwyh2jEz_7rnD63ZII3ZsoemJl3zy2uIWsW3wv8YhXSI4CWZG5j8P9JlmBwIaQTZo87rPucq7iIW95bCKEEiyTI3J8WtAJH1QTXeT_CPjHPGanA8HROYKUy-K9oY1VjLy-7Do2ls_ffOlE5jXdcRDf0m6l2o8DXNq-zBomAvfYBcYNiYClovW7ah5EeFRLPD15xsMlDIxxFlvqRfTVsF5UXRRwD3xmowLdb8tV9RwVjnZrxyWS4Lo6u4dWBC3ooTjVMqVJ4k060sF67VzO_.svg)