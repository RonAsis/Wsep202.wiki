| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid owner and a valid manager of a valid store. | Removing a valid manager, by a valid owner who appointed the manager, from his valid store. | The manager is removed from the store's managers and the system indicates it. |
| 2 | Valid/registered user that isn't an owner. | Removing a valid manager, from a valid store, by a valid user that isn't an owner. | The manager is not removed from the store's managers and the system indicates it. |
| 3 | Invalid manager. | Removing an invalid manager (a manager that isn't a user), from a valid store, by a valid owner. | The manager is not removed from the store's managers and the system indicates it. |
| 4 | Null value. | Removing a manager, while one or more of the needed fields (owner/store ID/manager) are null. | The manager is not removed from the store's managers and the system indicates it. |
| 5 | Empty value/field. | Removing a manager, while one or more of the needed fields (owner/store ID/manager) are empty. | The manager is not removed from the store's managers and the system indicates it. |
| 6 | Valid owner of a valid store and a valid manager that wasn't appointed by the owner. | removing a manager, while the manager wasn't appointed by the owner. | The manager is not removed from the store's managers and the system indicates it. |