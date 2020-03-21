# UC 3.1: Login to system

Description: A registered consumer can login to the trading system identically: login to the system using identifying information and password. When successful user login is completed the user will be identified as a subscription buyer.

Actors: Registered user.

## Preconditions:
1. The system is started up successfully and home page of the System is displayed.
2. The user needs to be registered in the System to complete the login successfully.

## Postconditions:
1. The user will be identified by the system as a registered user.
2. A proper message is displayed on screen.
3. The system will give the user an option to logout from it.

## MSS:
1. The user ask to login into the system.
2. The system ask the user for identifying information and password.
3. The user types his identifying information and password.
4. The system validates the data.
5. The system will add the user to the logged in users list. 
6. The system displays a confirmation message on screen: “Your login was successful”.

## Alternative Scenarios:

4.a. The User types wrong identifying information or password.

4.b. The system displays an error message accordingly and lets the opportunity to fix the inserted inputs.


## Acceptance Tests Ucs (positive and negative)
1. Success scenario will be to check if the inserted identifying information and password are valid than connect to the system as a registered user. The difference between this case (3.1) to case 2.2 success scenario will be if the given information is valid than the system will save the user details.
2. Failure scenario will be the same as in case 2.2. 

## Data Sets for the Test:
1. The difference between case 2.2 to case 3.1 is we don’t need to check credit card because the user is already signed up. 
2. Another difference is that in case 3.1 we check if the password and the identifying information are equal to the information that was given when the user signed up. In case 2.2 we check if the information that was given is valid according to the trading system policy. 

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/ZP6nJWCn38RtF8L7Ai4BCA0EW5IfJ2ti9ZQdY5nSsGvLtvxaJa1rAe8XZkpy_lmdMPkZUXrp25XTIXrVMGD6Jn_e3C_MiXxWvWvs9tCURm7jVIzR6LAvMlr8vzCmRrtUsoRne-Y6k7XwIn4zIMzRClE4gwrwpuufspKSqEmeIgipvfVy1NEYDlM20U9b1RD39mFDQC12ttH0POYYoj4l34AYRdMwxy2qATja_g-fouUWP8UCfrsDaSsUsiAX--Ti_8UzeqePVWC-g8gUuGg5TGljIpy1.png)

# UC 3.2: Logout from the system

Description: A registered user can exit the system by using the logout option in the can log on to the trading system.				

Actors: Registered user. 

## Preconditions:
1. The user needs to be logged-in to the Trading System to complete the logout successfully.

## Postconditions:
1. The user will not be identified by the system as a subscription buyer.
2. The homepage will be shown again and the option to login will be available again.

## MSS:
1. The user ask to logout from the system.
2. The system will check if the user is logged in.
3. The system will remove the user from the logged in users list.
4. The system will return to the homepage.
5. The system will show the login option again.

## Alternative Scenarios:
2.a. The system did not complete the logout and user is still logged in.

5.a. The system did not display the log-in option again. 

## Acceptance Tests Ucs (positive and negative)

1. Data: The user is logged in to system. 
Expected Result: Success: home page is shown again, and the login option is available again.
2. Data: The user information wasn’t in the logged in list.
Expected Result: Failure: the system didn’t find the user in the logged in list and couldn’t remove him from list, so the user remains logged in. 

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/ZL112W8n3Bpt5Jck1p-m1zcJAEn141yGRUWMsWQQTCNVsxB8YY9ucP39P2Pa4CMi9GPZi2Yd4g-K3TxKpwW45wbT0zZkuFmGfTX3OCT5krBfpIfTfcOfxt8l8pj7zfYwRxcbJmQ3GhDkCNKBV09bq8b0VYLaYZnJEtEVERxIHY_wL-9gs2nwa8dl1uvqGaVLW98rGuNwf2S0.png)


### UC 3.7: File a complaint

Description: Filing a complaint to administrators about a purchase made in the event of a constraint integrity.			

Actors: Registered user, Administrator.

## Preconditions:
1. The user needs to be logged-in to the Trading System to file a complaint.
2. There needs to be an administrator in the Trading System.
3. Purchase that been made. 

## Postconditions:
1. The complaint has been filed.
2. An administrator handled the complaint.

## MSS:
1. The user chooses to file a complaint.
2. The system shows the complaint page.
3. The user writes the complaint.
4. The user sends the complaint.
5. The system accepted the complaint and saved it.
6. An active administrator read the complaint and handled it.
7. The system sends a message to the user with the administrator answer.

## Alternative Scenarios:
3.a. The system didn’t get the complaint or didn’t save it. 

5.a. The complaint wasn’t handled by any administrator.
5.b. The user didn’t get any answer from the system.

## Acceptance Tests Ucs

1. Data: A complaint was written and sent.
Expected Result: Success: an administrator handled the complaint and returned an answer to the user.

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/bP713e8m343l-ueUuU0FS30GZMSJz0CgQsHnwynM9FwzGm8gUl7IfMlVMvkLKJ18vwnIs8ddpfqeA6p4t508ZZ5bGu3L6kfx5785OBpiVDXuTxLeMFPufXSnDgdn6AY1BY2sllyWilpBsmSZLB6kYNNMJCrR4ZGsvc_A2QZnHhCq2PT3Q5hUe1MOpN0YOcYHjIKDF_nZwRyNbeiZnvv2bXUedU7gcHtyx5GgBQlA5D8VF000.png)
