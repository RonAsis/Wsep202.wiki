### Description:
limits the amount the buyer can buy

### Actor:
User, Product, Store

### Parameters:

1\. The User.

2\. Product.

3\. Min Amount.

4\. Max Amount.

5\. The Store.


# Add New Policy

### Post-conditions:
A new purchase policy is added to the store

### Actions:

1\. The User chooses to add a new product policy to his store.

2\. The User chooses the product.

3\. The User inserts the min amount and max amount.

4\. The system creates a new policy.

5\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

6\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL112W8n3Bpt5Jagh1_m87lnBgm-8BPH2cspfAcwlxTT1HVr4iBCP399dnL5Imm6Yt8gyKnYq2eBd79jMu7D3eOfAyKje7C73jvEgrAPX94w68LTiTf1zAaMV7IGgm6jcv6_eT9xt61GI7I7SRO0ArH9PrxitpL77fhLGj8IRS5okh14LCy98kMCLp8KCW69iFpezmtz29CpZhxJBP3vzhxAwcUU.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing product policy.

2\. The User inserts the changes.

3\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL3D2i8m3BxtAN9Kc2-mW-pYNPW-G6pZBApDI5DnRsyx1OTw2U7xoq-N54Lp60rcvPZ3XSIWLHOufzBM0hizz7DI2YsGythaqTjvamiLCL03ax3BLXi8FfQ2ZmPIIQ1jJV9tL7hx3OuAqs87UyCua3Clvl-C4_SrPwMf-xHWELvP0ghd285Ime4CZOc0H5X-z8UAVeJH6KVVgwsGvVAkoCfVdW00.png)
