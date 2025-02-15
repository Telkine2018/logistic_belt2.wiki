# Objective

This mod allows to control the flow of items that are a carried by belt as in the logistic bots system.

It introduces a new kind of combinator: the logistic belt controller.

To use it:

- put two chests (of any kind) on map
- create a belt line between the two chests using transport belt, underground belt, splitter, linked belt 
- put 2 logistic belt combinators at the beginning and at the end of the belt line with the correct orientation

![](https://drive.google.com/uc?export=download&id=1_-qvCBAbISf2uBzThhmkOqJNzIkTBCw1)

- use the GUI to define the requested items in the ending chest

![](https://drive.google.com/uc?export=download&id=1EUEfFYxdRVEAC_or0nAZv29wNm0JOk5c)

- use the GUI to define the provided items in the starting chest

![](https://drive.google.com/uc?export=download&id=1P5SCgjMffbH4aPtZ9W9dTxnsntsZIKRP)

if the count of items in the ending chest is lower than the requested items - the delivery count, items will be sent on the line by the start combinator (from the start chest).

There can be any number of chest that provided or requested chest in the network. Intermediate chest with no requested and no provided items need no additional parameters to work. Request are automatically routed from provider chest to requester chest (if there is belt with logistic combinator between).

This mod is a rework of the logistic belt mod with a few modifications. If the older mod is loaded, their entities are mutated to the entities of this mod. The older mod can be removed afterward. The requests are now gathered at the chest level.

# Other entities

A router is a linked chest that shares its content with the neighbor router to easily change the configuration of a belt network. For balancing, only 6 router can be placed and connected. The limit can be increased with specific research.

The overflow combinator allows to send to a belt only the items that exceeds a given threshold.

# Sushi belt

The mod contains also a new combinator to create easily sushi belt.

To create a sushi belt:

- Put a chest containing items
- Put a sushi combinator next to the chest
- create a belt line connected to the sushi controller
- in the GUI of the sushi controller, define the items to send on each lane of the belt line

# Compatibility

- tested with "Ultimate belt", "Factorissimo 3"

# An game with samples

 [Demonstration samples](https://drive.google.com/uc?export=download&id=11Lfdv_gHD0_2sTpzuIwN86B415pg12mp)

