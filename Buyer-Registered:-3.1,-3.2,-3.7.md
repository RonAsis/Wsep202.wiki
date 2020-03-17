UC 3.1: Login to system

Description: A registered consumer can login to the trading system identically: login to the system using identifying information and password. When successful user login is completed the user will be identified as a subscription buyer.

Actors: Registered user.

Preconditions:
1. The system is started up successfully and home page of the Trading System* is displayed.
2. The user needs to be registered in the Trading System* to complete the login successfully.

Postconditions:
1. The user will be identified by the system as a subscription buyer.
2. A proper message is displayed on screen.
3. The system will give the user an option to logout from it.

MSS:
1. The user ask to login into the system.
2. The system ask the user for identifying information and password.
3. The user types his identifying information and password.
4. The system validates the data.
5. The system displays a confirmation message on screen: “Your login was successful”.

Alternative Scenarios:

2.a. The Guest regrets on performing registration and ask to go back to home page.
2.b. The system displays home page.

4.a. The User types wrong identifying information or password.
4.b. The system displays an error message accordingly and lets the opportunity to fix the inserted inputs.


Acceptance Tests Ucs (positive and negative)
1. Success scenario will be to check if the inserted identifying information and password are valid than connect to the system as a registered user. The difference between this case (3.1) to case 2.2 success scenario will be if the given information is valid than the system will save the user details.
2. Failure scenario will be the same as in case 2.2. 

Data Sets for the Test:
1. The difference between case 2.2 to case 3.1 is we don’t need to check credit card because the user is already signed up. 
2. Another difference is that in case 3.1 we check if the password and the identifying information are equal to the information that was given when the user signed up. In case 2.2 we check if the information that was given is valid according to the trading system policy. 

Sequence diagram:

 ![](https://plantuml-server.kkeisuke.app/png/XOyx3i9030NxFOLBaE02AL3k01IK9kkDBEq7sLwYt1v74GKLZLqypJnxL4EnNd88sAtLNfua8ToL1CuNk0b6hlDrLQCoG6uprmD7giPfzG2ufYO5ZLizmGjLboRnwBB9-8r6luQ0sK3xD97gRxALRQK35Czmfk7Hkko5iA1-gTJzKifAG29D_absFY5dYivL7s7qvGz_0000.png)