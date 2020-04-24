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
[UC 2.8.2.1: Visible discount acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.8.2.1:-Visible-discount-acceptance-tests)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/RP51IyGm48Nl-HK3NXJQmge7AI8BzUX1MFRaAIRJTI1DGZ9PxBztgbrQjP3JUo_VJ5xscNNYCZYbTE7Wo_2EIKNHo53Kdk6O_mY7CJCElwJkGwSJRXY74gCRPqCbx26SCNqpgn-rXMC7FZHmspmqksO7nJCv42l2rPrw2_NJFB7L4-kPiWcIUGsEp7XT9b9CmHR3-KO1QCDqreoNDIV9CTZv6jZ9eomZ6V0pKa8h4O37khxCWHAdb8LENl92cIM0BYCm3GXzI0jDG2l8me0MGg8JUUt0B1IB6-kXjvlDLEjMgtMJ_phhKnZcokw5E9-zaELdlm00.svg)
