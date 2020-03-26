# Guest Buyer use case

## UC 2.3: Guest login

### Description: A guest login to the system by inserting an identifying details and password.

### Actors: User

### Preconditions: 
1. The user is a Guest in the system.

### Postconditions:
1. The user is logged in successfully in the system.

### Parameters: identifying details.

### Actions:
1. The Guest choose to login into the system.
2. The system ask the Guest for identifying details.
3. The Guest enters his identifying details.
4. The system validates the input and checks existence of such user in the system.
5. If found such user in the system with this  identifying details:
	1. The system login the user as a [BuyerRegisteredUser](https://github.com/RonAsis/Wsep202/wiki/Glossary-Version-0#-buyer-registered-usersubscriber-)
	2. The system returns indication about successful login.
6. If there is no such user in the system or input is invalid:
	1. The system returns a fail indication.

![AT2 3](https://user-images.githubusercontent.com/37221013/77661201-fed49e00-6f82-11ea-9604-7ecab1375825.png)


### System sequence diagram:
![seq2.3](https://plantuml-server.kkeisuke.app/png/ROz12i9034NtESKiTT4B59GYda3n06Cdba2QbfcCCBSthQE2kWdavV-Vf4lge-QH0NpMIV9unGYpCUffzgBkahx0kIJ54SpGAzszubEob6PVfwtBrhOxdWQI3GKKfLiX6OwedZXjF-PNd6TTJOwIYpYGqOW1N1KqbhsigCc7N32UthBr0kI4xez1CZEW10ZuixKpRjy_0000.png)
