### Description:
Composed from simple discounts as visible and conditional discounts.

### Actor:
User, Discount, Store

### Parameters:

1\. The User.

2\. List of Discounts.

3\. The Store.


# Add New Policy

### Post-conditions:
A new discount policy is added to the store

### Actions:

1\. The User chooses to add a new composed policy to his store.

2\. The User chooses the discounts for this discount.

3\. The User inserts the operator for the discount. 

4\. The system creates a new policy.

5\. If the user is not an owner:

1. The system reurns an error message to the user

6\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL112i903BplAt9Kg1_eGNhnBbGV47UZ5BgRacIL_jxTAbZKImWpayaadHgAvJWwpCOfnmk9GsyiSDRIrWAxFVIp6iKMC8GZZuEVDxam2ICr40Rrd9Df0poHO1bkG4kbRRKQxcZqDd0u6YHwmBIOW1SgP70lzk-Y4_VLQYMfcLhmdAui4MtW195KyKQEHYKW4POV_Q6Y7s4ABj1tkXMoNDyLMVdD4m00.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing composed policy.

2\. The User inserts the changes.

3\. If the user is not an owner:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL112W8n3Bpt5Jagh1_m87lnBgm-8BPnBRJDqgJ2_jvs5LpKImWpayaalIXcBJ4OBCgfn2jbWrOvmqLgsmhi3Z3CeXJtGCxhYOEtywPKAc6a3fmNooMfTC0JPQpJ7KYjj6rU_e5ARmU3GM5Q3C3UCOtap8lvl-NCG_DPQLgYFLXEDyuHrNE2I28uag4W19Gpvn_ziQ4VONB6qNUq5RBStbTP_SmJ.png)
