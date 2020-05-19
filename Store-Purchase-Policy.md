### Description:
limits the amount of products the buyer can buy in store

### Actor:
User, Store

### Parameters:

1\. The User.

2\. Min Amount.

3\. Max Amount.

4\. The Store.


# Add New Policy

### Post-conditions:
A new purchase policy is added to the store

### Actions:

1\. The User chooses to add a new Store policy to his store.

2\. The User inserts the min amount and max amount.

3\. The system creates a new policy.

4\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

5\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL1B2W8n3Dtt55agZ1UOXSp6lJ1wWDX6ARIDfAawjxST1GTrymXv7ruoP4NH4eF1efnAF94OjCe2nrp71h3PmZXbfTW3EhVduEsqAfL96Ac3w5C5V7IGgu_MpUzlgFHs6GmAYUvmdPrWXIhfp8lzctxWiKKj9Ar83vRJcIMYUauGAMUyaA6G2KY4vKU_QzkFC3dZwBlTOZEVF5HPVSWJ.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing store policy.

2\. The User inserts the changes.

3\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL1B2W8n3Dtt55agZ1Tm8RDnBumU8BPnBBIDfAaujxST1GTrymXv7rxIPqNH4eF1efnAF9COjCe2frp71h3PmJ1bfRW5SbuF7BoTLgLI2IDr47sgW8yESZNIkWNuEogzRGQ3mcrsWRrY6icP5_C_-iX3orbeMeqjM4uNbeZgEK6ad74aGo4Ja0ZBZtxVjXzXSiRHTxN5PZwuhxBwZYS0.png)
