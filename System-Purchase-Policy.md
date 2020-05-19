### Description:
limits the days that the store does not work in

### Actor:
User, Store

### Parameters:

1\. The User.

2\. Days.

3\. The Store.


# Add New Policy

### Post-conditions:
A new purchase policy is added to the store

### Actions:

1\. The User chooses to add a new system policy to his store.

2\. The User chooses the days that the stores does not work in.

3\. The system creates a new policy.

4\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

5\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL1B2W8n3Dtt55agZ1Tm8RDnBumU8BPH1jf6abIPszkEWeEw2U7zU4clXc8bHOV5E9Tq9d7eZGLEMjSsOBE3OLAZj0KCuS1nzDEgL2PZeWu2Jjg1LW-jctUyez7RuJ0QP7h0RNQ15wfaS2_sR_AHXnQraBGIM_2SBom9RUGCYLJnIewY4f08ouz-tz2FC0SNwBlT0fdFxQkiFkC9.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing system policy.

2\. The User inserts the changes.

3\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL3D2i8m3BxtAN9Kc2-mW-pYNPW-G6pZBBIDDAcmjxUTWaEzXF3zyIM3A6OjCHWiogd42sM3LZd3MUhQ1kpsCCwY57iWv_N8mTjvKogLC5873cVfGAg9jiti7wZqjXWC2lV50VQ6QI9dNip_s1EFBMUbQHLwi9okd2EgvmIHH70YGq48A6VEF_f3Gp_2v8oZxsehP3bsgBBwYYS0.png)
