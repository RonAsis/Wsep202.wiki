| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid manager and a valid owner of a valid store. | Adding a valid permission to a valid manager by a valid owner to his valid store. | The permission is added as one of the manager's permissions and the system indicates it. |
| 2 | Valid/registered user that isn't an owner. | Adding a valid permission to a valid manager by a valid user that isn't an owner. | The permission is not added as one of the manager's permissions and the system indicates it. |
| 3 | Null value. | Adding a permission, while one or more of the needed fields are null. | The permission is not added as one of the manager's permissions and the system indicates it. |
| 4 | Empty value/field. | Adding a permission, while one or more of the needed fields are empty. | The permission is not added as one of the manager's permissions and the system indicates it. |
| 5 | Valid owner of a valid store and a valid manager that wasn't appointed by the owner. | Adding a permission, while the manager wasn't appointed by the owner. | The permission is not added as one of the manager's permissions and the system indicates it. |
| 6 | Invalid permission. | Adding an invalid permission, while all of the other needed fields are valid. | The permission is not added as one of the manager's permissions and the system indicates it. |