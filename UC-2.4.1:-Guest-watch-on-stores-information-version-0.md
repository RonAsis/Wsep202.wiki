# Guest Buyer use case

## UC 2.4: Guest information watch

### UC 2.4.1: Guest watch on stores information

### Description: A Guest can watch on information of stores.

### Actors: User.

### Precondition:
1. There are stores in the [Trading system](https://github.com/RonAsis/Wsep202/wiki/Glossary#-trading-system-management-).

### Postconditions:
1. The information of the selected store is displayed by the system.

### Parameters: 
1. selectedStore - the store which the user selected to watch over its information.

### Action:
1. The Guest ask to watch on stores information.
2. The system ask the user to select a store to watch on it's details from a list of all stores.
3. The user enter the requested selectedStore.
4. The system validates the inserted selectedStore.
5. If the selectedStore is exist:
   1. The system returns selectedStores's information.
6. If the selectedStore is not exist in the system:
   1. The system indicates that the the proccess for watching of selectedStore's information failed.

### Acceptance tests:
[UC 2.4.1: Guest watch on stores information acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.4.1-Acceptance-Tests-Guest-watch-on-store-information)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP2x2iCm34LtVuMsfaD-84F9MYXq29rA1zTMgC2nGwJqyVTL7j2IP97WwbnTePB5Tj8tmHZRIufzSyVEjAgHezP6WGilXEh3WetoJkXf1ITYAFbX7XRmik8UvrX9wf2p_G-UtLFBrJ4O2-0HF15BCNgkD-DnQTeC6V5Zh5F66D09-b5PHzeWKmmG0xur2YX2qBw-vd_JZfMhay70Q02MR6qfAE39MQ4KDyx6w8qfjUgRlm00.png)