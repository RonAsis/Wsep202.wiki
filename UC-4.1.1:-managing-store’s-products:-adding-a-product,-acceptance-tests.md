| Test number | Test Type | Reason | Expected outcome |
| --- | --- | --- | --- |
| 1 | Valid owner of a valid store. | Adding a valid product by a valid owner to his valid store. | The product is added to the store. |
| 2 | Valid/registered user that isn't an owner. | Adding a valid product by a valid user that isn't an owner. | The product is not added to the store and the system indicates it. |
| 3 | Null value. | Adding a product, while one or more of the needed fields are null. | The product is not added to the store and the system indicates it. |
| 4 | Empty value/field. | Adding a product, while one or more of the needed fields are empty. | The product is not added to the store and the system indicates it. |
| 5 | Negative amount/cost. | Adding a product, while the given amount/cost is negative. | The product is not added to the store and the system indicates it. |
| 6 | Invalid category. | Adding a product, while the given category is invalid. | The product is not added to the store and the system indicates it. |