# Use cases: buyer registered.
##  UC 3.1: Logout from the system

## Description: 
A registered user can exit the system by using the logout option in the can log on to the trading system.				

## Actors: User 

## Preconditions:
1. The user needs to be logged-in to the Trading System.

## Postconditions:
1. The user will not be identified by the system as a registered user.

## Actions:
1. The user ask to logout from the system.
2. The system will check if the user is logged in.
3. If the user is logged-in
   1. The system will change user status to logged-out
4. else 
   1. The system will return an error message.

## Acceptance Tests Ucs (positive and negative)

1. Data: The user is logged in to system. 
Expected Result: Success: user is logged-out 
2. Data: The user information wasn’t in the logged in list.
Expected Result: Failure: returns error message 

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/POyx3W8n34Hxdy8b57k1BT3U0N40avXLf7maVq3SdeGK86WiUVmyOszg9EOb0v1RgrwkB431qfsCyQAz6mMN4vwVQbnMp6rlRWVlyl63pYbGDbGFWLLnmS7WWtJix1mnLPZSy1k-AuPMRqaAMMeLE2iZYpJvuwRADKBatz0lvNqnR9thJxq0.png)


