**Glossary**

**This page outlines the meanings associated with terms used in this
project**

[Link-Administrator]{#Administrator .anchor}**Administrator:** a
[subscriber](#BuyerRegisteredUser) whose job it is to relate to
[buyer](#Buyer) and [seller](#Seller) inquiries, maintain fair and legal
commerce through the [trading system](#TradingSystemManagment), and
ensure proper system operation.

**Authentication details:** the personal details (such as first name,
last name, user name, date of birth, password etc.) inserted into the
[trading system](#TradingSystemManagment) by the [system
user](#BaseUser) when he register.

[]{#Buyer .anchor}**Buyer:** type of [system user](#BaseUser) who can
shop in the [system](#TradingSystemManagment). For example:
[BuyerRegisteredUser](#BuyerRegisteredUser), [Guest](#Guest), etc.

[]{#BuyerRegisteredUser .anchor}**Buyer registered user (subscriber):**
a [system user](#BaseUser) who registered to the [trading
system](#TradingSystemManagment) and has at the most one [shopping
bag](#ShoppingBag) for each [store](#Store). He can do any action a
[guest](#Guest) does except re-register.

**Charge system:** type of [external service
system](#ExternalServiceManagement) who receive the transaction details
and returns a confirmation/rejection about the collection.

[]{#ConditionalDiscount .anchor}**Conditional discount:** a type of
possible discount. Consists of discount duration, discount percentage
and discount terms. This discount presented to [buyers](#Buyer), but
defines conditions that they must make in order to receive the discount.

[]{#DiscountPolicy .anchor}**Discount policy:** determines a variety of
ways to purchase [product](#Product)s. Defines who may receive a
discount and in what way, when buying [product](#Product)s at the
[store](#Store), what types of discount, and what rules apply to them.

[]{#DiscountType .anchor}**Discount type:** represent different options
for discount on [products](#Product) in the [store](#Store). For
example:
[visible](#VisibleDiscount)/[conditional](#ConditionalDiscount)/[hidden](#HiddenDiscount)
discounts.

[]{#ExternalServiceManagement .anchor}**External service management:** a
system (in particular, not the [trading
system](#TradingSystemManagment)) that handles the collection of funds
and the supply of [product](#Product)s by receiving the transaction
details and returning confirmation or rejection of the service.

[]{#Guest .anchor}**Filter type:** the required manner to filter results
of a [product](#Product) search (ex: price range, [product](#Product)
rank, category, [store](#Store) rank, etc.).

**Filter value:** the actual product the user wishes to search for.

**Guest:** a [system user](#BaseUser) who is not register to the
[trading system](#TradingSystemManagment) but can visit it.

[]{#HiddenDiscount .anchor}**Hidden discount:** a type of possible
discount. Consists of discount duration, discount percentage and
discount code. This assumption is not visible to [buyers](#Buyer). The
[buyer](#Buyer) enters a discount code and if it is valid for the
[product](#Product) and its validity the [buyer](#Buyer) gets the
discount.

[]{#ImmediatePurchase .anchor}**Immediate purchase:** a type of
[store](#Store) purchase when the [user](#BaseUser) is required to pay
the amount specified in the [product](#Product) in order to buy it
immediately.

**Login (action):** a [registered user](#BuyerRegisteredUser) who wants
to enter to the [trading system](#TradingSystemManagment) as a known
member should enter his user name and a password. This causes the
[user](#BaseUser) to get in to the [system](#TradingSystemManagment) and
perform different actions on it.

[]{#LotteryPurchase .anchor}**Lottery purchase:** a type of
[store](#Store) purchase. The purchase defined by [product](#Product)
price and sale period. [Subscribers](#BuyerRegisteredUser) purchase
chances of winning the [product](#Product). The winner of the lottery
gets the [product](#Product).

**Manager permission:** options for managing permissions granted to a
[store manager](#SellerStoreManager).

**Policy:** contains various rules regarding purchase or discount rules.

[]{#Product .anchor}**Product:** describes a [product](#Product) in the
[store](#Store). Contains different characteristics (name, price,..).

[]{#PublicPurchase .anchor}**Public purchase:** a type of
[store](#Store) purchase. The purchase defined by the initial bid price
and the sale duration. The [product](#Product) will be sold to the
highest bidder.

[]{#PurchasePolicy .anchor}**Purchase policy:** Determines a variety of
ways to purchase [product](#Product)s. Composed from different
roles/laws and ways of combining them. Defines who allowed to buy
[products](#Product) at the [store](#Store), what the possible purchase
routes are, and what rules apply to them.

[]{#PurchaseType .anchor}**Purchase type:** represent different options
for shopping in the [store](#Store). For example:
[immediate](#ImmediatePurchase)/[public](#PublicPurchase)/[lottery](#LotteryPurchase)
purchase.

**Receipt:** an entity that containing the [user](#BaseUser)\'s purchase
history from a particular purchase.

**Register (action):** a [guest](#Guest) who wants to connect to the
[trading system](#TradingSystemManagment) as a known member should enter
his user name and a password. This causes the [user](#BaseUser) to
become familiar with the [system](#TradingSystemManagment).

[]{#Seller .anchor}**Seller:** a [system user](#BaseUser) who contact
the [buyers](#Buyer) and helps them during the purchase.

[]{#SellerStoreManager .anchor}**Seller store manager:** a [system
user](#BaseUser) who was appointed by the [seller store
owner](#SellerStoreOwner) that gave him administrative privileges.

[]{#SellerStoreOwner .anchor}**Seller store owner:** a [system
user](#BaseUser) that opened a [store](#Store) and became a
[seller](#Seller) who owns the [store](#Store).

[]{#ShoppingBag .anchor}**Shopping bag:** a collection of
[products](#Product) from one [store](#Store).

**Shopping Cart:** a collection (owned by the [buyer](#Buyer)) of all
[buyer\'s](#Buyer) [shopping bag](#ShoppingBag)s that were constructed
during his browsing in the [trading system](#TradingSystemManagment).

[]{#Store .anchor}**Store:** a space that allows the [seller](#Seller)
to interact with the [buyer](#Buyer). A [store](#Store) contains
identifying details and [product inventory](#ProductDao). A store must
contain [purchase policy](#PurchasePolicy), [discount
policy](#DiscountPolicy)[,]{.underline} [purchase type](#PurchaseType)
and [discount type](#DiscountType).

**Store management:** responsible for all issues related to
[store](#Store) management.

**Supply system:** type of [external service
system](#ExternalServiceManagement) who receive the package details and
returns a confirmation/rejection about the request for supply.

[]{#BaseUser .anchor}**System user (user type):** represent different
entities (roles) in the [trading system](#TradingSystemManagment) as
[sellers](#Seller) [(]{.underline}[seller store
manager](#SellerStoreManager) or [seller store
owner](#SellerStoreOwner)[)]{.underline}, [buyers](#Buyer) ([buyer
registered manager](#BuyerRegisteredUser), [guest](#Guest)) and
[managers (administrator)](#Administrator). Each [user](#BaseUser) can
represent more than one role at any moment.

[]{#TradingSystemManagment .anchor}**Trading system management:** is a
system that enables trading infrastructure between [sellers](#Seller)
and [buyers](#Buyer) at any time.

**User experience:** responsible for all issues related to
[user](#BaseUser) experience (finding [product](#Product) easily, word
completion,..).

**User management:** responsible for all issues related to
[user](#BaseUser) management.

**User security:** a class that is responsible for ensuring that a
subscriber\'s communication with the [system](#TradingSystemManagment)
is secure and not exposed to the environment, the privacy of the
[users](#BaseUser) (passwords are not exposed to [system
users](#BaseUser) and cannot be recovered, encryption of personal
information (ex. password) and protection of [user](#BaseUser) privacy).

[]{#VisibleDiscount .anchor}**Visible discount:** a type of possible
discount. Consists of discount duration and discount percentage. During
the discount duration the original price and the discount end time are
visible to the [buyers](#Buyer).
