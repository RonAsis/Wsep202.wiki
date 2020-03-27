# **System**

## **UC 1.1: Initializing the system**

### Description:
The system reboot includes opening the
trading system, calling the external systems, and appointing the
administrator.

### Actors:
User, external systems(charge system, supply system, security system).

### Preconditions:
1. The user is an Administrator in the system.

### Parameters:
Authentication details.

### Post-conditions:
1. The system started up successfully.
2. An administrator exists in the system.
3. There is a connection to the external systems.

### Actions:
1. The user opens the trading system.
2. The system calls the external systems.
3. If there were connection problems between the system and the external systems:  
            1. The system returns an error message accordingly.
4. Else:<br>
            1. The system check if there is an administrator registered in the system.<br>
            2. If there is no administrator exists in the system:<br>
                                                  2.1. The system asks from the user to register as an administrator to the system with the given 
                            authorization details.<br>
            3. The system returns a confirmation message accordingly.<br>

### Acceptance Tests Ucs (positive and negative):
![uc1 1](https://user-images.githubusercontent.com/37290904/77799624-4132d380-7086-11ea-8c70-7567d0e09f4f.jpg)

### System sequence diagram:
![1 1](https://user-images.githubusercontent.com/37290904/77230545-a0cc4300-6b9d-11ea-9077-7ee768b559f1.png)
