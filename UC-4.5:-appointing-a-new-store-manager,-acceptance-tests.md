| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid new manager and a valid owner of a valid store. | Adding a valid new manager by a valid owner to his valid store. | The manager is added as one of the store's managers and the system indicates it. |
| 2 | Valid/registered user that isn't an owner. | Adding a valid new manager by a valid user that isn't an owner. | The manager is not added as one of the store's managers and the system indicates it. |
| 3 | Null value. | Adding a manager, while one or more of the needed fields are null. | The manager is not added as one of the store's managers and the system indicates it. |
| 4 | Empty value/field. | Adding a manager, while one or more of the needed fields are empty. | The manager is not added as one of the store's managers and the system indicates it. |
| 5 | Adding a manager that is already a manager of the store. | Adding a manager, while the manager is already a manager of the store. | The manager is not added again as one of the store's managers and the system indicates it. |
| 6 | Adding a manager that is an owner of the store. | Adding a manager, while he is already an owner of the store. | The owner is not added as one of the store's managers and the system indicates it. |