# Use cases: buyer registered.

## UC 3.7: View personal purchase history

## Description: 
The user could see his own purchase history in the system. 			

## Actors: User

## Preconditions:
1. The user needs to be registered to the system. 

## Postconditions:
1. The user see's his purchase history.

## Actions:
1. The user asks to see his purchase history.
2. The system checks if the user is registered.
3. if the user is registered
   1. The system will look for all his purchases.
   2. The system sends the purchase history back to the user.
4. else 
   1. The system will send an error message back to the user.

## Acceptance Tests Ucs (positive and negative)

[UC 3.7: view purchase history acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-3.7-Acceptance-Tests-View-personal-purchase-history)

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/PO-n2iCm34HtVuN6TiWFP2WPEdGib7w0wXo9mKv0aXFozxMJeQLT13hUtN6T6elb59tZRFEKqmlYs5jOs41FBLyzr5peiQaXjRG4hFSiVcJ5BQZDifroOQum3b7F7_lXS1oDD7iFLMh8Hb35AIW9XX80GUyEjlRKlfPuqhMK8oe88hFy4RjAgQJo08UfTpr-gx-KVOlh2bVclW40.png)