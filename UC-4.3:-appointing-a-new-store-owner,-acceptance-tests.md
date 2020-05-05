| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid owner of a valid store. | Adding a valid new owner by a valid owner to his valid store. | The owner is added as one of the store's owners and the system indicates it. |
| 2 | Valid/registered user that isn't an owner. | Adding a valid new owner by a valid user that isn't an owner. | The owner is not added as one of the store's owners and the system indicates it. |
| 3 | Null value. | Adding an owner, while one or more of the needed fields are null. | The owner is not added as one of the store's owners and the system indicates it. |
| 4 | Empty value/field. | Adding an owner, while one or more of the needed fields are empty. | The owner is not added as one of the store's owners and the system indicates it. |
| 5 | Adding an owner that is already an owner of the store. | Adding an owner, while the owner is already an owner of the store. | The owner is not added again as one of the store's owners and the system indicates it. |