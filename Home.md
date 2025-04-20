# Objective

This mod allows to control the flow of items that are a carried by belt as in the logistic bots system.

It introduces a new kind of combinator: the logistic belt controller ![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/device-item.png?raw=true).

To use it:

- put two chests (of any kind) on map
- create a belt line between the two chests using transport belt, underground belt, splitter, linked belt 
- put 2 logistic belt combinators at the beginning and at the end of the belt line with the correct orientation

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/simple_belt.png?raw=true)

(wires are used only for statistics computation, not for routing)

- use the GUI to define the requested items in the ending chest

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/provide-chest.png?raw=true)

- use the GUI to define the provided items in the starting chest

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/request-chest.png?raw=true)

if the count of items in the ending chest is lower than ( *requested items* - *delivery count* ), items will be sent on the line by the start combinator (from the start chest). The throughput for a request is limited to (2 * *delivery count*) / s to avoid that bottlenecks.

There can be any number of chest that provided or requested chest in the network. Intermediate chest with no requested and no provided items need no additional parameters to work. Request are automatically routed from provider chest to requester chest (if there is belt between). A chest which is member of a logistic belt network is called a node.

The *Read mode* allows requests to be build from circuit signals connected to the node. The red signal gives the *request count*, the green signals gives the *delivery count*. If the *delivery count* is not present, it is set to ( *request count* ) / 5. 

* The read mode *Static* is the standard mode, the requests are defined in the setting panel. 
* The read mode *Read once* is the config mode, the requests are read from the circuit signals when some constant combinators change its values.
* read mode *Dynamic* . The requests are always read from the circuit signals 

The *Read content* checkbox of a chest should be switched off if the the *read mode* is not *static* .

For a router, the signals are read from the MASTER chest. It is set when a chest is edited and the *read mode* is changed. 

Routing is working with:

* Normal / modded chest
* Logistic chest
* Linked chest
* Infinity chest (for testing)
* Space Platform hub
* Landing Pad
* Agricultural tower
* Assembly machine (as provider)

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/image1.png?raw=true)

An example with only one belt to supply items:

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/image2.png?raw=true)

This mod is a rework of the logistic belt mod with a few modifications. If the older mod is loaded, their entities are mutated to the entities of this mod. The older mod can be removed afterward. The requests are now gathered at the chest level.

# Other entities

A router ![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/router-item.png?raw=true) is a linked chest that shares its content with the neighbor router to easily change the configuration of a belt network. For balancing, only 6 router can be placed and connected. The limit can be increased with specific research or in the settings.

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/router.png?raw=true)

The overflow combinator ![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/overflow-item.png?raw=true) allows to send to a belt only the items that exceeds a given threshold.

There is also a simple loader ![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/loader-item.png?rzw=true) available to upload items into a chest.

# Sushi belt

The mod contains also a new combinator ![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/sushi-item.png?raw=true) to create easily sushi belt .

To create a sushi belt:

- Put a chest containing items
- Put a sushi combinator next to the chest
- create a belt line connected to the sushi controller
- in the GUI of the sushi controller, define the items to send on each lane of the belt line

![](https://github.com/Telkine2018/resources/blob/main/logitic_belt2/sushi.png?raw=true)

# Hotkeys

- If you **shift right-click** on an assembly machine and then **shift left-click** on a node, you copy the ingredient of the current recipe in the requested items of the node.

# Trouble

It may happen that the changes of the direction of a belt is not properly detected. In this case, remove a logistic combinator on a lane and put it back.

# Compatibility

- tested with 

[AAI Containers & Warehouses](https://mods.factorio.com/mod/aai-containers)

[Factorissimo 3](https://mods.factorio.com/mod/factorissimo-2-notnotmelon)

[Iper Belt](https://mods.factorio.com/mod/iper-belt)

[Memory Storage](https://mods.factorio.com/mod/deep-storage-unit)

[Merging Chests](https://mods.factorio.com/mod/WideChests)

[Ultimate Belts Space Age](https://mods.factorio.com/mod/UltimateBeltsSpaceAge)

Space platform in Space Age

Quality in Space Age

Spoilage in Space Age (to speed up, an average value of spoilage is computed on input item and apply to output items)