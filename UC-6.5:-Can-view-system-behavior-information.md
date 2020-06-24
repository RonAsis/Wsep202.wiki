# Use cases: System administrator

## UC 6.5: Can view system behavior information.

### Description: 
1. The administrator can view the number of daily visitors to the system, across populations: guests, non-admin users or store owners, non-store owner managers, store owners and administrators. 

### Actors:
User.

### Pre-conditions:
1. The user is an Administrator in the system.

### Post-conditions:
info about the system dispalyed.

### Parameters:
administratorUsername, dates.

### Actions:

1. The User chooses to watch the number of visitor in the system.

2. The User choose wich visitor he wants to see (guests, registered, owners, etc) and required dates.

3. if the input is valid:

    1. The system desplays the info.

4. Else:

    1. an error message is sent.



### Acceptance Tests:
[UC 6.5: Can view system behavior information, acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-6.5:-Can-view-system-behavior-information,-acceptance-tests)

### System sequence diagram:
![plantuml (3)](https://user-images.githubusercontent.com/37290904/80273317-dc48b880-86d9-11ea-931c-0f61532c3125.png)
