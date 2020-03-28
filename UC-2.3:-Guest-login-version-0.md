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
![](https://plantuml-server.kkeisuke.app/svg/TP513e8m44NtFSKiSS45I3HeF8760rGOwoIba7R6XDjRe40mk6apl_DVExzbOErP6gkK5cwTD4_qgeiQLTHfn_08FyAz3uoDYeQAwQCPfvPXoK_fj029PN6qhI6NKOsEwTMJCrTaJJOSLlECc_Q1W9Luuduc6UHHmZgPixFmUo1McgbrEyWDGMtBV7aa510sO5NZFuQsF8u45C2ZeIX6dm9OeKC0QUwBzEXlIzkO3zg0i6DmOgr2LsykJvcKKOz_ymK0.svg)
