# Use cases: buyer registered.
##  UC 3.1: Login to system

## Description: 
A registered consumer can login to the trading system identically: login to the system using identifying information and password. When successful user login is completed the user will be identified as a subscription buyer.

## Actors: User

## Preconditions:
1. The user needs to be registered in the System.

## Postconditions:
1. The user will be identified by the system as a registered user.
2. A proper message is returned to the user.
3. The system will give the user an option to logout from it.

## Actions:
1. The user ask to login into the system.
2. The system ask the user for identifying information and password.
3. The user inserts his identifying information and password.
4. The system validates the data.
5. if the details and password are correct
   1. The system will add the user to the logged in users list. 
   2. The system returns a confirmation message to the user.
6. else (The User types wrong identifying information or password)
   1. The system returns an error message accordingly.

## Acceptance Tests Ucs (positive and negative)
1. Success scenario will be to check if the inserted identifying information and password are valid than connect to the system as a registered user. The difference between this case (3.1) to case 2.2 success scenario will be if the given information is valid than the system will save the user details.
2. Failure scenario will be the same as in case 2.2. 


## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/POzD2W8n34RtEKLswc8kC0kPEuW7Y9rFAVG7abJmzhQEeEWcaCVBbsGn5_MM4v4qhwNb2vGaUBoBWy_Mkr5uElBfOOuySwgtMFQ3hd29oGwVWSqXISxMGe0PJzowkZD-somA3bKLmMdpH_h8cpilrwXPFDP2I0Q6QjK_RwCeAwtuNVv5NlVJqht-uXC0.png)