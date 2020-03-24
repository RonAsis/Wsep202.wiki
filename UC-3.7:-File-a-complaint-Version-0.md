# Use cases: buyer registered.

## UC 3.7: File a complaint

## Description: 
Filing a complaint to administrators about a purchase made in the event of a constraint integrity.			

## Actors: 
Registered user, Administrator.

## Preconditions:
1. The user needs to be logged-in to the Trading System to file a complaint.
2. There needs to be an administrator in the Trading System.
3. Purchase that been made. 

## Postconditions:
1. The complaint has been filed.
2. An administrator handled the complaint.

## Actions:
1. The user chooses to file a complaint.
2. The system shows the complaint page.
3. The user writes the complaint.
4. The user sends the complaint.
5. The system accepted the complaint and saved it.
6. if the complait was handled
   1. An active administrator read the complaint and handled it.
   2. The system sends a message to the user with the administrator answer.
7. else (The complaint wasn’t handled by any administrator)
   1. The user didn’t get any answer from the system.

## Acceptance Tests Ucs

1. Data: A complaint was written and sent.
Expected Result: Success: an administrator handled the complaint and returned an answer to the user.

## Sequence diagram:

![](https://plantuml-server.kkeisuke.app/png/bP713e8m343l-ueUuU0FS30GZMSJz0CgQsHnwynM9FwzGm8gUl7IfMlVMvkLKJ18vwnIs8ddpfqeA6p4t508ZZ5bGu3L6kfx5785OBpiVDXuTxLeMFPufXSnDgdn6AY1BY2sllyWilpBsmSZLB6kYNNMJCrR4ZGsvc_A2QZnHhCq2PT3Q5hUe1MOpN0YOcYHjIKDF_nZwRyNbeiZnvv2bXUedU7gcHtyx5GgBQlA5D8VF000.png)