| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid administrator, valid user that didn't make any purchases. | Valid administrator viewing the purchase history of a valid user, that didn't make any purchases. | Empty list of user's purchases (the receipts). |
| 2 | Valid administrator, valid user that made purchases. | Valid administrator viewing the purchase history of a valid user, that made purchases. | A list of user's purchases (the receipts). |
| 3 | Invalid filed (invalid/unregistered administrator or/and invalid/unregistered user). | Viewing the purchase history of a user, while one or more of the needed fields are invalid. | View history fails and the system indicates it. |
| 4 | Valid/registered user that isn't an administrator. | Invalid administrator viewing the purchase history of a valid user. | View history fails and the system indicates it. |
| 5 | Null value. | Viewing the purchase history of a user, while one or more of the needed fields are null. | View history fails and the system indicates it. |
| 6 | Empty value/field. | Viewing the purchase history of a user, while one or more of the needed fields are empty. | View history fails and the system indicates it. |