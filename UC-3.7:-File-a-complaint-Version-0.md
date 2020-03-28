# Use cases: buyer registered.

## UC 3.7: File a complaint

## Description: 
Filing a complaint to administrators about a purchase made in the event of a constraint integrity.			

## Actors: User, Administrator

## Preconditions:
1. The user needs to be logged-in to the Trading System to file a complaint.
2. There needs to be an administrator in the Trading System.
3. Purchase that been made. 

## Postconditions:
1. The complaint has been filed.
2. The system returns a message back to the user about the complaint.

## Actions:
1. The user files the complaint.
2. The system accepted the complaint and saved it.
3. if the complait was handled
   1. An active administrator read the complaint and handled it.
   2. The system sends a message to the user with the administrator answer.
4. else (The complaint wasn’t handled by any administrator)
   1. The user didn’t get any answer from the system.

## Acceptance Tests Ucs

1. Data: A complaint was written and sent.
Expected Result: Success: an administrator handled the complaint and returned an answer to the user.

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/NOz13i9024Ntd8AbBdg1BaoDti1u09p1T1A6ciBOzFREs4ID6m8___DWCAVPInO0AZvfoJUUWOAd9pdZrUhK2dO7lApcd7ky9-7ZQSeFIQI-2wsZf7vcfoIs_yQt190uMWc1pR137na_6Lp8S2IDmX4sUqCrP8-ajbG-QuJ8_qj_bFULC5HVVUG5.png)