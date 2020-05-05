| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid owner of a valid store. | Removing a valid product, by a valid owner, from his valid store. | The product is removed from the store. |
| 2 | Valid/registered user that isn't an owner. | Removing a valid product, from a valid store, by a valid user that isn't an owner. | The product is not removed from the store and the system indicates it. |
| 3 | Invalid product. | Removing an invalid product (a product that isn't in the store), from a valid store, by a valid owner. | The product is not removed from the store and the system indicates it. |
| 4 | Null value. | Removing a product, while one or more of the needed fields (owner/store ID/ product Sn) are null. | The product is not removed from the store and the system indicates it. |
| 5 | Empty value/field. | Removing a product, while one or more of the needed fields (owner/store ID/ product Sn) are empty. | The product is not removed from the store and the system indicates it. |