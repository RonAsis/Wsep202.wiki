**[System]{.underline}**

**UC 1.1: Initializing the system**

[Description]{.underline}: The system reboot includes opening the
trading system, calling the external systems, and appointing the
administrator.

[Actors:]{.underline} Administrator.

[Preconditions]{.underline}:

None.

[Parameters:]{.underline}

User name: Admin

Password: Admin

[Post-conditions]{.underline}:

1\. The system started up successfully.

2\. Administrator appointed (there is a user in the database with
user-name: Admin, password: Admin).

3\. There is a connection to the external systems.

[MSS:]{.underline}

1\. The administrator opens the trading system.

2\. The system calls the external systems.

3\. If there were connection problems between the system and the
external systems:

1\. The system presents an error message accordingly.

4\. If the system check shows that there is not an administrator (user
with user-name: Admin, password:

Admin) registered in the system.

> 1\. The system registers an administrator (user with user-name: Admin,
> password: Admin) to the
>
> system.

5\. The system presents a confirmation message accordingly.

**Acceptance Tests Ucs (positive and negative)**

  ------------ -------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------
  **Action**   **Data**                                                                                     **Expected** **Result**
  1.1 System   Opening the trading system, calling the external systems and appointing the administrator.   Success: the system started up successfully, administrator appointed and there is a connection to the external systems.
               There were connection problems with external systems.                                        Failure: the system throws an error message accordingly.
  ------------ -------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------
