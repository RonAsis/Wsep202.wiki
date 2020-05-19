### Description:
limits the countries that the store can deliver to

### Actor:
User, Store

### Parameters:

1\. The User.

2\. Countries.

5\. The Store.


# Add New Policy

### Post-conditions:
A new purchase policy is added to the store

### Actions:

1\. The User chooses to add a new user policy to his store.

2\. The User inserts the countries of delivery.

4\. The system creates a new policy.

5\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

6\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL1B2W8n3Dtt55agZ1Tm8RDnBumU84wZ5Df6abIPszkEWeEw2I7lavVqQYXMKdHOZ7D9PnA7ex70IMlR2cnsC4ngbBQ0tXyuXd5QbOfaJDJ1o2MR1D8Ej0fftGp27OtUCeVH8DC3RhCKHg4AUlT2_zeVUMXM2qfBigsxyeKbeGNEa4WLh-GeAW69iFpmzstw8MRlF7sdMqpcc_jAgnzv0W00.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing user policy.

2\. The User inserts the changes.

3\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL3D2i8m3BxtAN9Kc2-mW-pYNPW-G6pZBBIDfAcmjxUTWaEzX93l9ryoP4NH4eF1efnAl90OjCe2vrpRLc2tXt7EIh47SbwF7BoTDwL22IDrOBaa5K-vWroLj6qE_e5ARvt1e71VP61lc2PoveNyzpxns7nMd9QZhulIbIMYUauGAMUSo53812J2yiC_jEc7c9nnz1rjDLak7Ygj_kC9.png)
