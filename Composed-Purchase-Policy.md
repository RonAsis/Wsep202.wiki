### Description:
Composed from simple purchase policies as store, system, shopping cart, product and product.

### Actor:
User, Purchase Policies, Store

### Parameters:

1\. The User.

2\. Purchase Policies.

3\. Operator

4\. The Store.


# Add New Policy

### Post-conditions:
A new purchase policy is added to the store

### Actions:

1\. The User chooses to add a new composed policy to his store.

2\. The User chooses the purchase policies.

3\. The system creates a new policy.

4\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

5\. Else:

1. The system adds the policy to the store

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL1B2W8n3Dtt55agZ1Tm8RDnBumU8BPH2sqp9AqojxST1GTr4qBU9o_fDQFa4eF1aZcLU2OnQ3CBdBIshS1c1yEacU8MqBa31s-dLQb8maWTZ4Ni3PLcm9Dse5LFw-RZxvZfhJOOCYHwm3WxW1Mge3ClzE-M8m_DQa5fWRPWELrO8cRF2IAfufKC1IKW4POV_hvDFyJaZAFlT8l9V7fVQVKnJm00.png)

# Edit Existing Policy

### Post-conditions:
The discount is updated

### Actions:

1\. The User chooses to edit an existing composed policy.

2\. The User inserts the changes.

3\. If the user is not an owner or a manager:

1. The system reurns an error message to the user

4\. Else:

1. The system change the policy according to the inserted changes

2. The system returns a confirmation message to the User.

### System sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/RL1B2W8n3Dtt55agZ1Tm8RDnBumU8BPnBFGp9AamjxST1GTr4qBU9o_fHP6rn62mQ4ubNeaDMiqC5wbjAx0xm32BKjm3EQ-d7BoTDwL22IDrC1MsTnHQ04_IWLG3sZOZ_q2bjznWK9WMDLH16icP5_9_nJaFpMV5QN7sO7EwPOweFYU8988Z6Gf2GCoPV_Z7DlqGapEElgEj9ilXVQNLjpm1.png)
