# Guest Buyer Use case

## UC 2.2: Guest registration

### Description: A guest can register to the system by inserting [authentication details](https://github.com/RonAsis/Wsep202/wiki/Glossary-Version-0#-authentication-details-).

### Actors: User

### Preconditions: 
1. The user is a [Guest](https://github.com/RonAsis/Wsep202/wiki/Glossary-Version-0#-guest-) in the system.

### Postconditions:
1. The User authentication details are saved successfully in the system.
2. The system shows a proper success indication
### Parameters: authentication details.

### Actions:
1. The User choose to register into the system.
2. The system ask the User for  inserting authentication details.
3. The User insert his personal authentication details.
4. The system validates by checking there is no other already registered user in system with the same inserted  authentication details.
5. If there is no such conflicted user in the system:
   1. The system saved successfully the user authentication details.
   2. The system displays success indication.
6. If there is such already registered user with the same details:
   1.  The system shows a fail indication.

### Acceptance Tests UC (positive and negative):

![AT2 2](https://user-images.githubusercontent.com/37221013/77661012-bddc8980-6f82-11ea-9816-c6fd2ee1fdab.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RKzB2i903Dtd55dgeXVeGYfu0_40SPhgm7HQ9edGspU3BK9nauJtoKiwKIfgOm8WqodR-EG2isCnn9couaCEm7qHvH4eQFoGybS0K1isburkiV0h-bHELzCtPxUJnYdVM2acEV_yspu_82bQtR9RkKUn45Xai9GMm4tRU4oDQtVQ6U0aZ7yaWySvtFCna7CFdHT_VWK0.png)
