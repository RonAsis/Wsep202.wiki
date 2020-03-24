# Use cases: buyer registered.
##  UC 3.2: Logout from the system

## Description: 
A registered user can exit the system by using the logout option in the can log on to the trading system.				

## Actors: 
Registered user. 

## Preconditions:
1. The user needs to be logged-in to the Trading System to complete the logout successfully.

## Postconditions:
1. The user will not be identified by the system as a subscription buyer.
2. The homepage will be shown again and the option to login will be available again.

## Actions:
1. The user ask to logout from the system.
2. The system will check if the user is logged in.
3. If the system found the user in the list
   1. The system will remove the user from the logged in users list.
   2. The system will return to the homepage.
4. else 
   1. The system will return to the homepage.

## Acceptance Tests Ucs (positive and negative)

1. Data: The user is logged in to system. 
Expected Result: Success: home page is shown again, and the login option is available again.
2. Data: The user information wasn’t in the logged in list.
Expected Result: Failure: the system didn’t find the user in the logged in list and couldn’t remove him from list, so the user remains logged in. 

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/ZP5D2i8m48NtESKiww8Nw4Aw4eKk1F40qOvf8Sb0PjBYxKrQfCKVT9EGDo_lUoGrYmuIdLLAHo4VtGM3qbVf1oq8Pqwdl42vXTET1Lq5bWn5AMAIDujrdgfvMzjxRiWOR0--UBUt-AfeAv2ZCoRTWjw344Y7mDy80HqDc6lk0hadhUbP_Y8kWJcY0kvet9F3epQO0j0o0eP0ePnwZPh1ay2Def_gsGJw6UBR3-ILChrqdMpfBnu0.png)


