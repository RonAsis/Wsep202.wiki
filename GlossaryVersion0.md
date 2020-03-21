# Glossary

## **This page outlines the meanings associated with terms used in this project**

**<h4 id="administrator"> Administrator: </h4>** a [subscriber](GlossaryVersion0#buyer-registered-user) 
whose job it is to relate to [buyer](GlossaryVersion0#buyer) and [seller](GlossaryVersion0#seller) inquiries, maintain fair and legal commerce through the [trading system](GlossaryVersion0#trading-system-management), and
ensure proper system operation.

**<h4> Authentication details: </h4>** the personal details (such as first name,
last name, user name, date of birth, password etc.) inserted into the
[trading system](#TradingSystemManagment) by the [system
user](#BaseUser) when he register.

**<h4 id="buyer"> Buyer: </h4>** type of [system user](#BaseUser) who can
shop in the [system](#TradingSystemManagment). For example:
[BuyerRegisteredUser](#BuyerRegisteredUser), [Guest](#Guest), etc.

**<h4 id="buyer-registered-user"> Buyer registered user(subscriber): </h4>** a [system user](#BaseUser) who registered to the [trading system](#TradingSystemManagment) and has at the most one [shopping
bag](#ShoppingBag) for each [store](#Store). He can do any action a
[guest](#Guest) does except re-register.

**<h4 id="charge-system"> Charge system: </h4>** type of [external service
system](#ExternalServiceManagement) who receive the transaction details
and returns a confirmation/rejection about the collection.

**<h4 id="conditional-discount"> Conditional discount: </h4>** a type of
possible discount. Consists of discount duration, discount percentage
and discount terms. This discount presented to [buyers](#Buyer), but
defines conditions that they must make in order to receive the discount.

**<h4 id="discount-policy"> Discount policy: </h4>** determines a variety of
ways to purchase [product](#Product)s. Defines who may receive a
discount and in what way, when buying [product](#Product)s at the
[store](#Store), what types of discount, and what rules apply to them.

**<h4 id="discount-type"> Discount type: </h4>** represent different options
for discount on [products](#Product) in the [store](#Store). For
example: [visible](#VisibleDiscount)/[conditional](#ConditionalDiscount)/[hidden](#HiddenDiscount)
discounts.

**<h4 id="external-service-management"> External service management: </h4>** a
system (in particular, not the [trading system](#TradingSystemManagment)) that handles the collection of funds
and the supply of [product](#Product)s by receiving the transaction
details and returning confirmation or rejection of the service.

**<h4 id="filter-type"> Filter type: </h4>** the required manner to filter results
of a [product](#Product) search (ex: price range, [product](#Product)
rank, category, [store](#Store) rank, etc.).

**<h4 id="filter-value"> Filter value: </h4>** the actual product the user wishes to search for.

**<h4 id="guest"> Guest: </h4>** a [system user](#BaseUser) who is not register to the
[trading system](#TradingSystemManagment) but can visit it.

**<h4 id="hidden-discount"> Hidden discount: </h4>** a type of possible
discount. Consists of discount duration, discount percentage and
discount code. This assumption is not visible to [buyers](#Buyer). The
[buyer](#Buyer) enters a discount code and if it is valid for the
[product](#Product) and its validity the [buyer](#Buyer) gets the
discount.

**<h4 id="immediate-purchase"> Immediate purchase: </h4>** a type of
[store](#Store) purchase when the [user](#BaseUser) is required to pay
the amount specified in the [product](#Product) in order to buy it
immediately.

**<h4> Login (action): </h4>** a [registered user](#BuyerRegisteredUser) who wants
to enter to the [trading system](#TradingSystemManagment) as a known
member should enter his user name and a password. This causes the
[user](#BaseUser) to get in to the [system](#TradingSystemManagment) and
perform different actions on it.

**<h4 id="lottery-purchase"> Lottery purchase: </h4>**
a type of [store](#Store) purchase. The purchase defined by [product](#Product)
price and sale period. [Subscribers](#BuyerRegisteredUser) purchase
chances of winning the [product](#Product). The winner of the lottery
gets the [product](#Product).

**<h4> Manager permission: </h4>** options for managing permissions granted to a
[store manager](#SellerStoreManager).

**<h4 id="policy"> Policy: </h4>** contains various rules regarding purchase or discount rules.

**<h4 id="product"> Product: </h4>**
describes a [product](#Product) in the [store](#Store). Contains different characteristics (name, price,..).

**<h4 id="public-purchase"> Public purchase: </h4>**
a type of [store](#Store) purchase. The purchase defined by the initial bid price
and the sale duration. The [product](#Product) will be sold to the
highest bidder.

**<h4 id="purchase-policy"> Purchase policy: </h4>**
determines a variety of ways to purchase [product](#Product)s. Composed from different
roles/laws and ways of combining them. Defines who allowed to buy
[products](#Product) at the [store](#Store), what the possible purchase
routes are, and what rules apply to them.

**<h4 id="purchase-type"> Purchase type: </h4>**
represent different options for shopping in the [store](#Store). For example:
[immediate](#ImmediatePurchase)/[public](#PublicPurchase)/[lottery](#LotteryPurchase)
purchase.

**<h4> Receipt: </h4>** an entity that containing the [user](#BaseUser)\'s purchase
history from a particular purchase.

**<h4> Register (action): </h4>** a [guest](#Guest) who wants to connect to the
[trading system](#TradingSystemManagment) as a known member should enter
his user name and a password. This causes the [user](#BaseUser) to
become familiar with the [system](#TradingSystemManagment).

**<h4 id="seller"> Seller: </h4>** a [system user](#BaseUser) who contact
the [buyers](#Buyer) and helps them during the purchase.

**<h4> Seller store manager: </h4>**
a [system user](#BaseUser) who was appointed by the [seller store
owner](#SellerStoreOwner) that gave him administrative privileges.

**<h4 id="seller-store-owner"> Seller store owner: </h4>** a [system
user](#BaseUser) that opened a [store](#Store) and became a
[seller](#Seller) who owns the [store](#Store).

**<h4 id="shopping-bag"> Shopping bag: </h4>**
a collection of [products](#Product) from one [store](#Store).

**<h4> Shopping Cart: </h4>** a collection (owned by the [buyer](#Buyer)) of all
[buyer\'s](#Buyer) [shopping bag](#ShoppingBag)s that were constructed
during his browsing in the [trading system](#TradingSystemManagment).

**<h4 id="store"> Store: </h4>**
a space that allows the [seller](#Seller) to interact with the [buyer](#Buyer). A [store](#Store) contains
identifying details and [product inventory](#ProductDao). A store must
contain [purchase policy](#PurchasePolicy), [discount
policy](#DiscountPolicy)[,]{.underline} [purchase type](#PurchaseType)
and [discount type](#DiscountType).

**<h4> Store management: </h4>** responsible for all issues related to
[store](#Store) management.

**<h4> Supply system: </h4>** type of [external service
system](#ExternalServiceManagement) who receive the package details and
returns a confirmation/rejection about the request for supply.

**<h4 id="user-type"> System user (user type): </h4>**
represent different entities (roles) in the [trading system](#TradingSystemManagment) as
[sellers](#Seller) [(]{.underline}[seller store
manager](#SellerStoreManager) or [seller store
owner](#SellerStoreOwner)[)]{.underline}, [buyers](#Buyer) ([buyer
registered manager](#BuyerRegisteredUser), [guest](#Guest)) and
[managers (administrator)](GlossaryVersion0#administrator). Each [user](#BaseUser) can
represent more than one role at any moment.

**<h4 id="trading-system-management"> Trading system management: </h4>**
is a system that enables trading infrastructure between [sellers](#Seller)
and [buyers](#Buyer) at any time.

**<h4> User experience: </h4>** responsible for all issues related to
[user](#BaseUser) experience (finding [product](#Product) easily, word
completion,..).

**<h4> User management: </h4>** responsible for all issues related to
[user](#BaseUser) management.

**<h4> User security: </h4>** a class that is responsible for ensuring that a
subscriber\'s communication with the [system](#TradingSystemManagment)
is secure and not exposed to the environment, the privacy of the
[users](#BaseUser) (passwords are not exposed to [system
users](#BaseUser) and cannot be recovered, encryption of personal
information (ex. password) and protection of [user](#BaseUser) privacy).

**<h4 id="visible-discount"> Visible discount: </h4>**
a type of possible discount. Consists of discount duration and discount percentage. During
the discount duration the original price and the discount end time are
visible to the [buyers](#Buyer).
