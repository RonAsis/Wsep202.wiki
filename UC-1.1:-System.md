# **System**

## **UC 1.1: Initializing the system**

### Description:
The system reboot includes opening the
trading system, calling the external systems, and appointing the
administrator.

### Actors:
User, External systems (charge system, supply system, security system).

### Preconditions:
1. The user is an Administrator in the system.

### Parameters:
Authentication details.

### Post-conditions:
1. The system started up successfully.
2. An administrator exists in the system.
3. There is a connection to the external systems.

### Actions:
1\. The User opens the trading system.

2\. The system calls the external systems.

3\. If there were connection problems between the system and the external systems:

1. The system returns an error message accordingly and not rising.

4\. Else:

1. The system check if there is an administrator registered in the system.

2. If there is no administrator exists in the system:

     1.  The system isn't rising up and returns an error message accordingly.

     1.  The system asks the user to enter the username and the password for the admin.

3. The system returns a confirmation message accordingly.

### Acceptance Tests Ucs (positive and negative):
![uc1 1](https://user-images.githubusercontent.com/37290904/77804659-287beb00-7091-11ea-85e0-f53afea8e3bc.jpg)

### System sequence diagram:
![plantuml](https://user-images.githubusercontent.com/37290904/80253040-310c1500-8681-11ea-858e-fd0225eac8dd.png)
