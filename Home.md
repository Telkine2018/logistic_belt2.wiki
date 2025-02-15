# Objective

This mod allows to control the flow of items that are a carried by belt as in the logistic bots system.

It introduces a new kind of combinator: the logistic belt controller ![](https://cdn.discordapp.com/attachments/1340421374396862594/1340424927416680574/device-item.png?ex=67b24f7e&is=67b0fdfe&hm=3716e0a9de455537169553b54c8db1c897ba14610355dcd72d0ad272481d665a&).

To use it:

- put two chests (of any kind) on map
- create a belt line between the two chests using transport belt, underground belt, splitter, linked belt 
- put 2 logistic belt combinators at the beginning and at the end of the belt line with the correct orientation

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340423567380185170/simple_belt.png?ex=67b24e3a&is=67b0fcba&hm=572b0e79e0e1e0f2238a47af2e2acdb425f4ecd3a9f5cc47e939729e4c6f00ec&)

- use the GUI to define the requested items in the ending chest

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340424926083158097/provide-chest.png?ex=67b24f7e&is=67b0fdfe&hm=b497cad81ab9f356febe7ed8aaa1b93f9718218d4c9ffe53ad27e3904db3ba23&)

- use the GUI to define the provided items in the starting chest

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340424925667786954/request-chest.png?ex=67b24f7e&is=67b0fdfe&hm=16f32c4eff7ff53f0610cb6414bf29b51b83570d84c0a4a867fb0997d059d477&)

if the count of items in the ending chest is lower than the requested items - the delivery count, items will be sent on the line by the start combinator (from the start chest).

There can be any number of chest that provided or requested chest in the network. Intermediate chest with no requested and no provided items need no additional parameters to work. Request are automatically routed from provider chest to requester chest (if there is belt with logistic combinator between).

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340423567992557639/image1.png?ex=67b24e3a&is=67b0fcba&hm=f3016cf0fad15b2167725f8333e2493a25860af06edd8aaeb0193addfb6754b3&)

This mod is a rework of the logistic belt mod with a few modifications. If the older mod is loaded, their entities are mutated to the entities of this mod. The older mod can be removed afterward. The requests are now gathered at the chest level.

# Other entities

A router ![](https://cdn.discordapp.com/attachments/1340421374396862594/1340427512353783878/router-item.png?ex=67b251e6&is=67b10066&hm=d10ced730cb983ec7ba08aa06bdeb0aed615fb3154a9308c7d19a452662193ed&) is a linked chest that shares its content with the neighbor router to easily change the configuration of a belt network. For balancing, only 6 router can be placed and connected. The limit can be increased with specific research or in the settings.

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340427513234718720/router.png?ex=67b251e7&is=67b10067&hm=4f4657eb6a4f444f131600c2b0eaf5b4402a85f31a7226e651203c7220810cca&)

The overflow combinator ![](https://cdn.discordapp.com/attachments/1340421374396862594/1340424927005904956/overflow-item.png?ex=67b24f7e&is=67b0fdfe&hm=0422382e70f77d97b0d59374ce89434c87d5eacf44d109d3acae0b322456a3ff&) allows to send to a belt only the items that exceeds a given threshold.

There is also a simple loader ![](https://cdn.discordapp.com/attachments/1340421374396862594/1340424926527750194/loader-item.png?ex=67b24f7e&is=67b0fdfe&hm=21b9f0ea558e0ad7a286cc61d89cb973b227a978cbad54ba66ee8de9ff50366a&) available to upload items into a chest.

# Sushi belt

The mod contains also a new combinator ![](https://cdn.discordapp.com/attachments/1340421374396862594/1340427513536446647/sushi-item.png?ex=67b251e7&is=67b10067&hm=01e2cb323baba64328529c09637fdc02265e5463a19cbc9d485532012a50ad20&?ex=67b251e6&is=67b10066&hm=d10ced730cb983ec7ba08aa06bdeb0aed615fb3154a9308c7d19a452662193ed&) to create easily sushi belt .

To create a sushi belt:

- Put a chest containing items
- Put a sushi combinator next to the chest
- create a belt line connected to the sushi controller
- in the GUI of the sushi controller, define the items to send on each lane of the belt line

![](https://cdn.discordapp.com/attachments/1340421374396862594/1340427513234718720/router.png?ex=67b251e7&is=67b10067&hm=4f4657eb6a4f444f131600c2b0eaf5b4402a85f31a7226e651203c7220810cca&)

# Compatibility

- tested with 

[AAI Containers & Warehouses](https://mods.factorio.com/mod/aai-containers)

[Factorissimo 3](https://mods.factorio.com/mod/factorissimo-2-notnotmelon)

[Iper Belt](https://mods.factorio.com/mod/iper-belt)

[Memory Storage](https://mods.factorio.com/mod/deep-storage-unit)

[Merging Chests](https://mods.factorio.com/mod/WideChests)

[Ultimate Belts Space Age](https://mods.factorio.com/mod/UltimateBeltsSpaceAge)

# A game with samples

[A game with samples](https://drive.google.com/file/d/11Lfdv_gHD0_2sTpzuIwN86B415pg12mp/view?usp=sharing)



