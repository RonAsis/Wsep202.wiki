# Guest Buyer Use case

## UC 2.2: Guest registration

### Description: A guest can register to the system by inserting authentication details* and password.

### Actors: User

### Preconditions: 
1. The user is a Guest in the system.

### Postconditions:
1. The User authentication details and password are saved successfully in the system.
2. The system shows a proper success indication
### Parameters: authentication details.

### Actions:
1. The User choose to register into the system.
2. The system ask the User for  inserting authentication details.
3. The User insert his personal authentication details.
4. The system validates by checking there is no other already registered user in system with the same inserted  authentication details.
5. If there is no such conflicted user in the system:
   1. The system saved successfully the user authentication details.
   2. The system displays success indication.
6. If there is such already registered user with the same details:
   1.  The system shows a fail indication.

### Acceptance Tests UC (positive and negative):

![AT2 2](https://user-images.githubusercontent.com/37221013/77321280-9d11fb00-6d1a-11ea-842e-f8e534bd1cef.png)


### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/RP113i8W44Ntd89bNVG2JJGrCV40nWCWJ9K4QCFCQ7fxfvROfErcW9d_-1zQ99E9Or3ACFM9umEo6gJdhHzC8dt7LUCs8a5Knf9_6u9PC1LTdygmqIpdvlY1OFi8rM5H5tfUT2t8X1RWoe2a7ApLc-ipFBtiSdLcUa6IR8Pydov0nWVSsidh0lqy_YWuZMmj87OSmgXqqIwHobWcsqGG4FGEqud_Ff2SQgN8Lty1.png)
