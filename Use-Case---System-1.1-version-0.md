# **System**

## **UC 1.1: Initializing the system**

### Description:
The system reboot includes opening the
trading system, calling the external systems, and appointing the
administrator.

### Actors:
Administrator.

### Preconditions:
None.

### Parameters:
User name: Admin
Password: Admin

### Post-conditions:
1. The system started up successfully.
2. Administrator appointed (there is a user in the database with user-name: Admin, password: Admin).
3. There is a connection to the external systems.

### Actions:
1. The administrator opens the trading system.
2. The system calls the external systems.
3. If there were connection problems between the system and the
external systems:  <br>
            1. The system presents an error message accordingly.
4. If the system check shows that there is not an administrator (user
with user-name: Admin, password: Admin) registered in the system.  <br>
            1. The system registers an administrator (user with user-name: Admin, password: Admin) to the system.
5. The system presents a confirmation message accordingly.

### Acceptance Tests Ucs (positive and negative):
![uc1 1](https://user-images.githubusercontent.com/37290904/77230516-7bd7d000-6b9d-11ea-93a7-d0e3283d0aae.jpg)

### System sequence diagram:
![1 1](https://user-images.githubusercontent.com/37290904/77230545-a0cc4300-6b9d-11ea-9077-7ee768b559f1.png)
