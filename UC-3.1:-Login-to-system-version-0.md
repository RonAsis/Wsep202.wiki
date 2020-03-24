# Use cases: seller store owner.
##  UC 3.1: Login to system

## Description: 
A registered consumer can login to the trading system identically: login to the system using identifying information and password. When successful user login is completed the user will be identified as a subscription buyer.

## Actors: 
Registered user.

## Preconditions:
1. The system is started up successfully and home page of the System is displayed.
2. The user needs to be registered in the System to complete the login successfully.

## Postconditions:
1. The user will be identified by the system as a registered user.
2. A proper message is displayed on screen.
3. The system will give the user an option to logout from it.

## Actions:
1. The user ask to login into the system.
2. The system ask the user for identifying information and password.
3. The user types his identifying information and password.
4. The system validates the data.
5. if the details and password are correct
   1. The system will add the user to the logged in users list. 
   2. The system displays a confirmation message on screen.
   3. The system sends the home page again.
6. else (The User types wrong identifying information or password)
   1. The system displays an error message accordingly and lets an opportunity to fix the inserted inputs.

## Acceptance Tests Ucs (positive and negative)
1. Success scenario will be to check if the inserted identifying information and password are valid than connect to the system as a registered user. The difference between this case (3.1) to case 2.2 success scenario will be if the given information is valid than the system will save the user details.
2. Failure scenario will be the same as in case 2.2. 

## Data Sets for the Test:
1. The difference between case 2.2 to case 3.1 is we don’t need to check credit card because the user is already signed up. 
2. Another difference is that in case 3.1 we check if the password and the identifying information are equal to the information that was given when the user signed up. In case 2.2 we check if the information that was given is valid according to the trading system policy. 

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/fPBFIWGn3CRlynGzkg0lu47seEB22iAgzzZ4iTXfbYHrsBUtdUAVNMT1yT2Mfbz--T9sgGPYUOXT1zauvU69f0DluGsCt8EMNPtSsONRxDHeE7UWh_UyvZwaayMNj9rsRQdocZQ9hrbMICd2S_1WWMlQ8JDEk5oYbsGGefwwBQYEBBZunloGFq8CMAhE640wZ40qLyaE6zf1ma-w0o7dMOIypHG2n6frwhSdNALrKFjLrPyi3BgDiDjaxqdrjWpewO-iTgdwmkCD3tJN01ILzZjasMzm54xzSKjN8Yp_CNJabIdXJFAoXCkFUmS0.png)