# Guest Buyer Use case

## UC 2.2: Guest registration

### Description: A guest can register to the system by inserting [authentication details](https://github.com/RonAsis/Wsep202/wiki/Glossary-Version-0#-authentication-details-).

### Actors: User

### Preconditions: 
1. The user is a [Guest](https://github.com/RonAsis/Wsep202/wiki/Glossary#-guest-) in the system.

### Postconditions:
1. The User authentication details are saved successfully in the system.
2. The system returns a proper success indication
### Parameters: authentication details.

### Actions:
1. The User choose to register into the system.
2. The system ask the User for  inserting authentication details.
3. The User insert his personal authentication details.
4. The system apply secured process on the authentication details using the SecuritySystem.
5. The system validates by checking there is no other already registered user in system with the same inserted  authentication details.
6. If there is no such conflicted user in the system:
   1. The system saved successfully the user authentication details.
   2. The system displays success indication.
7. If there is such already registered user with the same details:
   1.  The system returns a fail indication.

### Acceptance Tests UC (positive and negative):
[UC 2.2: Guest registration acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.2-Acceptance-Tests---Guest-registration)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/XL513i8W4BplA_QeXtw0Wwc9Fp0-0Ecsab3Qi8j9Vo-rr8hHU65XXfdPXPf51ucz0z1H1X_xAmKO4sQD7RKNlF07S9vOg2yXCZ5OcJAbZTYx5bgq07F1wf2L2WDrDkt2xXZbHZxPQB63Fv5ewtY_wRCVB7LsA88KTYHFY9ei_czPjbeUgrUJg90BOsZebuTsWd4USPsB6kHe336tqRa943Vx-ItKIYS6o37XbojjIatmU-mIHxw1EYtfqnu0.svg)