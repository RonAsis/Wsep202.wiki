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
![plantuml (3)](https://plantuml-server.kkeisuke.app/png/PO_D2i8m3CVlUOeS5RONy20JzWQYzsxD8D2rqgILlRsPKnIz1FB_o8zqeYvhcGE0AvfYcGVAu4RbwfJm8hR1Eh4zudaHfVc0bUdUEmxBbOKrPTaLI_IafadZhIXDVLbx-5pR-c1AKEHuAuhL1VQm6TWQOsKTp9pIQKX5tmG42a98EQVy7vyCR1tFerDE4IXw04-_u2_b-LXdENlz0G00.png)
