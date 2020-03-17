**Glossary**

**This page outlines the meanings associated with terms used in this
project**

**Administrator:** a [subscriber](#BuyerRegisteredUser) whose job it is
to relate to [buyer](#BuyerRegisteredUser) and [seller](#Seller)
inquiries, maintain fair and legal commerce through the [trading
system](#TradingSystemManagment), and ensure proper system operation.

**Authentication details:** the personal details (such as first name,
last name, user name, date of birth, password etc.) inserted into the
[trading system](#TradingSystemManagment) by the [system
user](#BaseUser) when he register.

[]{#BaseUser .anchor}**Base user (System users):** represent different
entities (roles) in the trading system as [sellers](#Seller)
[(]{.underline}[seller store manager](#SellerStoreManager) or [seller
store owner](#SellerStoreOwner)[)]{.underline}, [buyers (buyer
registered manager](#BuyerRegisteredUser)[)]{.underline} and [managers
(store manager)](#SellerStoreManager). Each [user](#BaseUser) can
represent more than one role at any moment.

[]{#BuyerRegisteredUser .anchor}**Buyer registered user (subscriber):**
a [system user](#BaseUser) who registered to the [trading
system](#TradingSystemManagment) and has at the most one [shopping
bag](#ShoppingBag) for each [store](#Store). He can do any action a
[guest](#Guest) does except re-register.

**Charge system:** type of [external service
system](#ExternalServiceManagement) who receive the transaction details
and returns a confirmation/rejection about the collection.

**Conditional discount:** a type of possible discount. Consists of
discount duration, discount percentage and discount terms. This discount
presented to [buyers](#BuyerRegisteredUser), but defines conditions that
they must make in order to receive the discount.

[]{#DiscountPolicy .anchor}**Discount policy:** determines a variety of
ways to purchase [product](#Product)s. Defines who may receive a
discount and in what way, when buying [product](#Product)s at the
[store](#Store), what types of discount, and what rules apply to them.

[]{#ExternalServiceManagement .anchor}**External service management:** a
system (in particular, not the [trading
system](#TradingSystemManagment)) that handles the collection of funds
and the supply of [product](#Product)s by receiving the transaction
details and returning confirmation or rejection of the service.

[]{#Guest .anchor}**Guest:** a [system user](#BaseUser) who is not
register to the [trading system](#TradingSystemManagment) but can visit
it.

**Hidden discount:** a type of possible discount. Consists of discount
duration, discount percentage and discount code. This assumption is not
visible to [buyer](#BuyerRegisteredUser)s. The
[buyer](#BuyerRegisteredUser) enters a discount code and if it is valid
for the [product](#Product) and its validity the
[buyer](#BuyerRegisteredUser) gets the discount.

**Immediate purchase:** a type of [store](#Store) purchase when the
[user](#BaseUser) is required to pay the amount specified in the
[product](#Product) in order to buy it immediately.

**Inquiry system**: a system that receives inquiries / complaints /
requests from the [system users](#BaseUser) and takes care of them.

**Lottery purchase:** a type of [store](#Store) purchase. The purchase
defined by [product](#Product) price and sale period.
[Subscribers](#BuyerRegisteredUser) purchase chances of winning the
[product](#Product). The winner of the lottery gets the
[product](#Product).

**Policy:** contains various rules regarding purchase or discount rules.

[]{#Product .anchor}**Product:** describes a [product](#Product) in the
[store](#Store). Contains different characteristics (name, price,..).

[]{#ProductDao .anchor}**Product DAO:** a repository of all the
[product](#Product) inventory that can be purchased at the
[store](#Store).

**Public purchase:** a type of [store](#Store) purchase. The purchase
defined by the initial bid price and the sale duration. The
[product](#Product) will be sold to the highest bidder.

[]{#PurchasePolicy .anchor}**Purchase policy:** Determines a variety of
ways to purchase [product](#Product)s. Composed from different
roles/laws and ways of combining them. Defines who allowed to buy
[products](#Product) at the [store](#Store), what the possible purchase
routes are, and what rules apply to them.

[]{#Receipt .anchor}**Receipt:** an entity that containing the
[user](#BaseUser)\'s purchase history from a particular purchase.

**Receipt DAO:** a repository of all the [receipts](#Receipt) that
exists in the [trading system](#TradingSystemManagment).

[]{#Seller .anchor}**Seller:** a [system user](#BaseUser) who contact
the [buyers](#BuyerRegisteredUser) and helps them during the purchase.

[]{#SellerStoreManager .anchor}**Seller store manager:** a [system
user](#BaseUser) who was appointed by the [seller store
owner](#SellerStoreOwner) that gave him administrative privileges.

[]{#SellerStoreOwner .anchor}**Seller store owner:** a [system
user](#BaseUser) that opened a [store](#Store) and became a
[seller](#Seller) who owns the [store](#Store).

[]{#ShoppingBag .anchor}**Shopping bag:** a collection of
[products](#Product) from one [store](#Store).

**Shopping Cart:** a collection (owned by the
[buyer](#BuyerRegisteredUser)) of all [buyer](#BuyerRegisteredUser)\'s
[shopping bag](#ShoppingBag)s that were constructed during his browsing
in the [trading system](#TradingSystemManagment).

[]{#Store .anchor}**Store:** a space that allows the [seller](#Seller)
to interact with the [buyer](#BuyerRegisteredUser). A [store](#Store)
contains identifying details and [product inventory](#ProductDao). A
store must contain [purchase policy](#PurchasePolicy), [discount
policy](#DiscountPolicy)[,]{.underline} [purchase type]{.underline} and
[discount type]{.underline}.

**Store DAO:** a repository of all the [store](#Store)s that exists in
the [trading system](#TradingSystemManagment).

**Store management:** responsible for all issues related to
[store](#Store) management.

**Supply system:** type of [external service
system](#ExternalServiceManagement) who receive the package details and
returns a confirmation/rejection about the request for supply.

[]{#TradingSystemManagment .anchor}**Trading system management:** is a
system that enables trading infrastructure between [sellers](#Seller)
and [buyers](#BuyerRegisteredUser) at any time.

**User DAO:** a repository of all the [system user](#BaseUser)s that
exists in the [trading system](#TradingSystemManagment).

**User management:** responsible for all issues related to
[user](#BaseUser) management.

**User security:** a class that is responsible for the security of the
system, the privacy of the [users](#BaseUser) (encryption of personal
information (ex. password), protection of user privacy and checking if
the entered password is correct).
