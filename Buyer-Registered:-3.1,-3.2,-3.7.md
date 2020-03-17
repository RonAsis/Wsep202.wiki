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

![](https://plantuml-server.kkeisuke.app/png/XP0z2W9138Nxd2Ab5bvW2zaBMFa3bd4dkmpCpa1-56zl5h5O5An2U7aVxwLN8p6V2m2vjUhpZGNWh2ous-D9AEKw7PzgF7TOsjJSDXxgDWo3vJiPhwzWjVs0NAZa5BQ4kOvDPhBSQj2AeVemi2f-CvP07Hv2f8axl3QN9Ksk-23z-4QF6boKaKMQ_CUy2IFbmWcu9W3eOyGxNW00.png)

UC 3.2: Logout from the system

Description: A registered user can exit the system by using the logout option in the can log on to the trading system.				

Actors: Registered user. 

Preconditions:
1. The user needs to be logged-in to the Trading System to complete the logout successfully.

Postconditions:
1. The user will not be identified by the system as a subscription buyer.
2. The homepage will be shown again and the option to login will be available again.

MSS:
1. The user ask to logout from the system.
2. The system will check if the user is logged in.
3. The system will remove the user from the logged in users list.
4. The system will return to the homepage.
5. The system will show the login option again.

Alternative Scenarios:
2.a. The system did not complete the logout and user is still logged in.

5.a. The system did not display the log-in option again. 

Acceptance Tests Ucs (positive and negative)

Action	Data	Expected Result
1. Data: The user is logged in to system. 
Expected Result: Success: home page is shown again, and the login option is available again.
2. Data: The user information wasn’t in the logged in list.
Expected Result: Failure: the system didn’t find the user in the logged in list and couldn’t remove him from list, so the user remains logged in. 

Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RSyz3i8m30NWtQTu8mnSe0Fg7O03XDIa4Vb1jaF5xKd62YRhoVOdUrPpOYqd8jUibfRlB4GtPS7fZAku9PPm-QXndf1ggCqEhNUFVS5RV3lZ_HJjqX_4h-oVY0yCPf215yJIlMJGvZshubSP9qtGjMvOQsQyN60YJifWaIheeIn4DFVI7_e2.png)


