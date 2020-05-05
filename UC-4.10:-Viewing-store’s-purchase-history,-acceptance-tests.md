| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid owner of a valid store. | Viewing the store's purchase history by one of its owners. | The store's history purchase is returned to the owner. |
| 2 | Valid/registered user that isn't an owner. | Viewing the store's purchase history by a user that isn't one of the store's owners. | The store's history purchase isn't returned to the user and the system indicates it. |
| 3 | Null value. |  Viewing a store's purchase history, while one or more of the needed fields are null. | The store's history purchase isn't returned to the user and the system indicates it. |
| 4 | Empty value/field. | Viewing a store's purchase history, while one or more of the needed fields are empty. | The store's history purchase isn't returned to the user and the system indicates it. |
| 5 | Invalid store | Viewing a store's purchase history, while the given store ID isn't valid (there isn't a store with that ID). | The store's history purchase isn't returned to the user and the system indicates it. |
