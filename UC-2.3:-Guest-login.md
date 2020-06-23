# Guest Buyer use case

## UC 2.3: Guest login

### Description: A guest login to the system by inserting an identifying details and password.

### Actors: User

### Preconditions: 
1. The user is a Guest in the system.

### Postconditions:
1. The user is logged in successfully in the system.

### Parameters: authentication(identifying) details.

### Actions:
1. The Guest choose to login into the system.
2. The system ask the Guest for identifying details.
3. The Guest enters his identifying details.
4. The system performs secured process on the authentication details.
5. The system validates the input and checks existence of such user in the system.
6. If found such user in the system with this  authentication details:
	1. The system login the user as a [BuyerRegisteredUser](https://github.com/RonAsis/Wsep202/wiki/Glossary#-buyer-registered-usersubscriber-)
	2. The system returns indication about successful login.
7. If there is no such user in the system or input is invalid:
	1. The system returns a fail indication.

### Acceptance Tests (negative and positive):
[UC 2.3: Guest Login acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.3-Acceptance-Tests-Guest-login)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/TP0n2iCm34LtdK9ZE-G26KeeEK5B3w36QX0uDjXo8RUluv0cfdInqKVlwqjTL0gQ9Wj0IRrBqvC3qA3o9cLyn5p1yc9pmViSbQSMhH_5dL9MUrOI6y-m8siJh5-XU4X1TDxeaRL8R7gcWjTMkrC50jGrDeT4SJCi7W26_xgGLLpceKGCF4fMCma7qsNT5gzfvd3xDfGR0Dl8o27uy0kyycWKPsGW5U-0dQc3h04EIhbkb_lo_Jy0.png)
