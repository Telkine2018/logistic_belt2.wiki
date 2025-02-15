# Objective

This mod allows to control the flow of items that are a carried by belt as in the logistic bots system.

It introduces a new kind of combinator: the logistic belt controller ![](https://drive.google.com/uc?export=download&id=1mHC9fgCyBzB06BvFTz22NdYMOF2LVYWE).

To use it:

- put two chests (of any kind) on map
- create a belt line between the two chests using transport belt, underground belt, splitter, linked belt 
- put 2 logistic belt combinators at the beginning and at the end of the belt line with the correct orientation

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340423567380185170/simple_belt.png?ex=67b24e3a&is=67b0fcba&hm=572b0e79e0e1e0f2238a47af2e2acdb425f4ecd3a9f5cc47e939729e4c6f00ec&)

- use the GUI to define the requested items in the ending chest

![](https://drive.google.com/uc?export=download&id=1P5SCgjMffbH4aPtZ9W9dTxnsntsZIKRP)

- use the GUI to define the provided items in the starting chest

![](https://drive.google.com/uc?export=download&id=1EUEfFYxdRVEAC_or0nAZv29wNm0JOk5c)

if the count of items in the ending chest is lower than the requested items - the delivery count, items will be sent on the line by the start combinator (from the start chest).

There can be any number of chest that provided or requested chest in the network. Intermediate chest with no requested and no provided items need no additional parameters to work. Request are automatically routed from provider chest to requester chest (if there is belt with logistic combinator between).

![](https://drive.google.com/uc?export=download&id=1CVNsR0JeHPTv586eZvtvg1QDIO9nsTS0)

This mod is a rework of the logistic belt mod with a few modifications. If the older mod is loaded, their entities are mutated to the entities of this mod. The older mod can be removed afterward. The requests are now gathered at the chest level.

# Other entities

A router ![](https://drive.google.com/uc?export=download&id=1nyLG_DPt-VpDh0lDQbPoHON2APqCTg4l) is a linked chest that shares its content with the neighbor router to easily change the configuration of a belt network. For balancing, only 6 router can be placed and connected. The limit can be increased with specific research or in the settings.

![](https://drive.google.com/uc?export=download&id=1AdWLkk-rywfWE7vpC09E3JSGGVRVvtgy)

The overflow combinator ![](https://drive.google.com/uc?export=download&id=1PXaWdMWropzm3AuGsU5XSwVMTi_QLf_s) allows to send to a belt only the items that exceeds a given threshold.

There is also a simple loader ![](https://drive.google.com/uc?export=download&id=1-jGzs5Z4xZV9Nme1r2qqtt7L7JYaoT1w) available to upload items into a chest.

# Sushi belt

The mod contains also a new combinator ![](https://drive.google.com/uc?export=download&id=1TxFhnKz96XbMwVpsPONc9MGkifNcSFJ0) to create easily sushi belt .

To create a sushi belt:

- Put a chest containing items
- Put a sushi combinator next to the chest
- create a belt line connected to the sushi controller
- in the GUI of the sushi controller, define the items to send on each lane of the belt line

![](https://drive.google.com/uc?export=download&id=1NgtF4QYkfulrq_iFmH9kJO_b7eKs84Hi)

# Compatibility

- tested with 

[AAI Containers & Warehouses](https://mods.factorio.com/mod/aai-containers)

[Demonstration samples](https://drive.google.com/uc?export=download&id=11Lfdv_gHD0_2sTpzuIwN86B415pg12mp)

[Factorissimo 3](https://mods.factorio.com/mod/factorissimo-2-notnotmelon)

[Iper Belt](https://mods.factorio.com/mod/iper-belt)

[Memory Storage](https://mods.factorio.com/mod/deep-storage-unit)

[Merging Chests](https://mods.factorio.com/mod/WideChests)

[Ultimate Belts Space Age](https://mods.factorio.com/mod/UltimateBeltsSpaceAge)

# A game with samples

[A game with samples](https://drive.google.com/file/d/11Lfdv_gHD0_2sTpzuIwN86B415pg12mp/view?usp=sharing)



