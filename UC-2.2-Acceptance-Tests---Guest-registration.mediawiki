## Testing Table for Guest registration:
Test Number
Test Type
Test Data
Reason
Expected Outcome
1
Valid user
Username = “username”, First name = “name”,
Last name = “lname”,
Password = “pass”
Registration of user with unused- valid username and details.
The user is registered in the system
2
Invalid user
Username = “username”, First name = “bob”,
Last name = “sponge”,
Password = “weakPassword”
Registering with already used username and check if the registration failed.
Registration failed.
System indicates about it.
3
Null value
Username = null,
 First name = “bobi”,
Last name = “boten”,
Password = “strongPassword”
Registering a user with null value username.
Registration failed and system indicates about it.
4
Null value
Username = “username2”, First name = “April”,
Last name = “Oneil”,
Password = null
Registering a user with null value password.
Registration failed and system indicates about it.
5
Null value
Username = “username3”, First name = null,
Last name = “billabong”,
Password = “somePass”
Registering a user with null value firstname.
Registration failed and system indicates about it.
6
Null value
Username = “username4”, First name = “Feb”,
Last name = null,
Password = “anotherPass”
Registering a user with null value lastname.
Registration failed and system indicates about it.
7
Invalid
Username = “”,
 First name = “bobi”,
Last name = “boten”,
Password = “strongPassword”
Registering a user with empty username.
Registration failed and system indicates about it.
8
Invalid
Username = “username2”, First name = “April”,
Last name = “Oneil”,
Password = “”
Registering a user with empty password.
Registration failed and system indicates about it.
9
Invalid
Username = “username3”, First name = “”,
Last name = “billabong”,
Password = “somePass”
Registering a user with empty firstname.
Registration failed and system indicates about it.
10
Invalid
Username = “username4”, First name = “Feb”,
Last name = null,
Password = “anotherPass”
Registering a user with null value lastname.
Registration failed and system indicates about it.
