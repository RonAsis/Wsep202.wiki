# Use cases: buyer registered.
##  UC 3.2: open a store

## Description: 
A registered consumer can open a store. When a registered consumer opens a store he becomes the first store owner, in addition to being a registered consumer.

## Actors: User, Store

## Preconditions:
1. The user needs to be registered in the System.

## Postconditions:
1. The user will be identified by the system as a store owner.
2. A proper message is returned to the user.
3. There will be a new store in the system.

## Parameters:
1. store details

## Actions:
1. The user ask to open a new store with required store details.
4. The system validates the data.
5. if the details are ok
   1. The system will open a new store.
   2. The system addes the user to owners of store.
   3. The system returns a confirmation message to the user.
6. else 
   1. The system returns an error message accordingly.

## Acceptance Tests Ucs (positive and negative)

[UC 3.2: open store acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-3.2-Acceptance-Tests-Open-a-store)

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/POyz3i8m38Ltdy8Z3Br01zI16rGSmAHFQgNyeDYXulOawG22vKds--ndJsgIhGHF9CLIBE6EJE9iUug1Rrgh9ZnSU7wf8OoS7eYpfOoJDht2PFDw_amT88atrk8SL7bWMy6Tvrsqxw23QwjRnCWITQzvy8e_3pcdQiM55lm6VNNwmJHLhlxq1W00.png)