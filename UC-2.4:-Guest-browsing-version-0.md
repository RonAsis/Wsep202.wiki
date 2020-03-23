# Guest Buyer use case

## UC 2.4: Guest browsing

### Description: A guest can watch on information of stores and their products.

### Actors: Guest.

### Preconditions: 
1. The system is started up successfully and home page of the Trading System is displayed.

### Postconditions:
1. Stores list and their products list are displayed for the user.

### Parameters: storesList[i] – the store that the Guest select to browse at. 
		-1<i<amount of stores in the list.

### Actions:
1. The Guest ask for browsing.
2. The system get a list of optional stores which are available to select.
3. The Guest select the store storeList[i] from the list in aim to browse over its products.
4. The system returns a list of products the store offers for the Guest to watch.

![](https://user-images.githubusercontent.com/37221013/77194284-5ccb3680-6ae8-11ea-8fc0-88650ac3209a.png)

### System sequence diagram:
![](https://plantuml-server.kkeisuke.app/png/ZP712iCW44Jl-GgFwQ4_46X9JwNGGo77a8FHfGY9YhkczEyhLaYb2NXH67VUpc2Bn1tvUQegxibeFu_WAXiq9PJbcjZL0rAcT6yac8D1a5euGHg9v_6SdXk6P1pWNI4rfz6P5q8NbVgmEXFgU_rudq2NQTgTbx1328WO8ziUCVsmuVhBR9sHNb2M-f6qcwvNQA-6uXe1W6M0WbvPGfQoRPPhGSlmiHy0.png)