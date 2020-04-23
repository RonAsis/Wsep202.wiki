# Guest Buyer use case

## UC 2.3: Guest login

### Description: A guest login to the system by inserting an identifying details and password.

### Actors: User

### Preconditions: 
1. The user is a Guest in the system.

### Postconditions:
1. The user is logged in successfully in the system.

### Parameters: authentication(identifying) details.

### Actions:
1. The Guest choose to login into the system.
2. The system ask the Guest for identifying details.
3. The Guest enters his identifying details.
4. The system performs secured process on the authentication details.
5. The system validates the input and checks existence of such user in the system.
6. If found such user in the system with this  authentication details:
	1. The system login the user as a [BuyerRegisteredUser](https://github.com/RonAsis/Wsep202/wiki/Glossary#-buyer-registered-usersubscriber-)
	2. The system returns indication about successful login.
7. If there is no such user in the system or input is invalid:
	1. The system returns a fail indication.

### Acceptance Tests (negative and positive):
[UC 2.3: Guest Login acceptance tests](https://github.com/RonAsis/Wsep202/wiki/UC-2.3-Acceptance-Tests-Guest-login)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/svg/XP5H3e8m38RVUue-wWCN8D6WyGGQ3p2XmIPZaAqpuVOM612CnfSj_TV_s_gl26AynCO2c2YjYys3F7IgSScTSOBty27S-Y3KW1fAuPSHcbg69JkcqnoZbld1jZMxtIdAavm2Z73hBYI6RTYl_fauxGE4okXP-XbMaumILSdy7xaXmBRCbdTYZc43Xef-COoLSIhaW9vgLb5zWBX2XmpIwEVOaxykRMD4P0FX5uEBrWAvQdDvogHGNR_d3G00.svg)
