### Description:
Composed of discount duration, discount percentage and discount terms. Similar to an visible discount, this discount is also presented to buyers, but defines conditions that must be met to receive the discount.

### Parameters:

1\. The User.

2\. List of Products.

3\. Percentage of Discount.

4\. End Date.

5\. Term Of Discount

6\. The Store.

# Add New Policy

### Post-conditions:

A new discount policy is added to the store.

### Actions:

1\. The User chooses to add a new conditional policy to his store.

2\. The User chooses the products for this discount.

3\. The User inserts the precentage of discount and end date.

4\. The system creates a new policy.

5\. If the user is not an owner:

1. The system reurns an error message to the user

6\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL112i903BplAt9Kg1_m83teNQW-8Ev6ANGt9PjL-dkpLR2ebp3C33D3sgmeMkBWi2Yd4Yya3hsom3aRh0SsE-Ych1ItW24SUUZzj2gc98pKm2WSYjTiYCHJKhmPIodiKGruJg7NdbC3sN9fNVFxksdlL8U3Gg87Z7CoU24JWtkfVzjFtDMeXQKEtTQkAql4MWUHShOfZePCG28iF_v3PJ_655oWxtKBPdv9QpPxs1C0.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing conditional policy.

2\. The User inserts the changes.

3\. If the user is not an owner:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL112i8m4Bpd5NjKg1_m83teNQW-O4tMMcYoija8_RsRAbZKInXc9ZF3jbbHjCJHOL5E9Lv877fbWNCsM1_OxA2RibBS0eL1ZpmEVbeLan96Qk0k78hNR8Z4KrBiZQKKzgW6F2VxDN1g85imhMl1y33j7UjmLBZFgU1lc7eAxgNyhpvnLtCMdZfpMukkB15h5qJAsNOu6ZC1YR3y-0-L_HXJS86-fosO-I2jsUnSJm00.png)
