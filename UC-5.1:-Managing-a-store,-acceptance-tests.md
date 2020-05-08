| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid manager, valid store that has no purchases made in it. | Valid manager viewing the purchases' history of a valid store, that has no purchases made in it. | Empty list of store purchases (the receipts). |
| 2 | Valid manager, valid store that has purchases that were made in it. | Valid manager viewing the purchases' history of a valid store, that has purchases that were made in it. | A list of store purchases (the receipts). |
| 3 | Invalid filed (invalid/unregistered manager or/and invalid store). | Viewing the purchases' history of a store, while one or more of the needed fields are invalid. | View history fails and the system indicates it. |
| 4 | Valid/registered user that isn't a manager. | Invalid manager viewing the purchases' history of a valid store. | View history fails and the system indicates it. |
| 5 | Null value. | Viewing the purchases' history of a store, while one or more of the needed fields are null. | View history fails and the system indicates it. |
| 6 | Empty value/field. | Viewing the purchases' history of a store, while one or more of the needed fields are empty. | View history fails and the system indicates it. |