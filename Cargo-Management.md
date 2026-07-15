Cargo Management is Slimefun's item transportation system.<br>
With it, you can quickly and automatically move items between containers or [machines](https://github.com/Massira53531/Slimefun-Local/wiki/Electric-Machines) over virtually any distance.

A cargo management network requires a [cargo manager](https://github.com/Massira53531/Slimefun-Local/wiki/Cargo-Manager). It allows items to be transported and gives you information about your network.

Placing [input](https://github.com/Massira53531/Slimefun-Local/wiki/Input-Node) and [output nodes](https://github.com/Massira53531/Slimefun-Local/wiki/Output-Node) on a container or machine allows the items in it to enter or exit the network, respectively. These nodes have to be in the direct range of a cargo manager, or they can be connected to one with [connector nodes](https://github.com/Massira53531/Slimefun-Local/wiki/Connector-Node).

Items in a cargo network are transported over a maximum of 16 separate channels, each labelled with a different color of wool.

For more information on the specific items in this category, see the table of contents below.

## Table of contents
* [Cargo Motor](https://github.com/Massira53531/Slimefun-Local/wiki/Cargo-Motor)
* [Cargo Manager](https://github.com/Massira53531/Slimefun-Local/wiki/Cargo-Manager)
* [Cargo Node (Connector)](https://github.com/Massira53531/Slimefun-Local/wiki/Connector-Node)
* [Cargo Node (Input)](https://github.com/Massira53531/Slimefun-Local/wiki/Input-Node)
* [Cargo Node (Output)](https://github.com/Massira53531/Slimefun-Local/wiki/Output-Node)
* [Advanced Cargo Node (Output)](https://github.com/Massira53531/Slimefun-Local/wiki/Advanced-Output-Node)
* [Trash Can](https://github.com/Massira53531/Slimefun-Local/wiki/Trash-Can)

Cargo

Cargo scares people but it is quite simple when you get the hang of it. It operates off of the core concept of an input and an output connected with supplementary connector blocks. 

In order to work cargo you need the following. 
Cargo manager
Cargo Input
Cargo Output 
Cargo Connectors
The Cargo Manager

A cargo manager is the requirement of every cargo network, as it allows the transfer of items between the nodes in its range. However It does not move items by itself: instead, it must be connected to input and output nodes using cargo nodes.

To be connected, a cargo manager must be aligned within 6 blocks of a cargo node, in a straight line (no diagonals). As well there can only be one cargo manager per cargo network and only connector nodes can be used to extend its range.
Cargo connector
Cargo connectors have a range as follows 


This is the standard range for a cargo connector. 6 blocks in all cardinal directions as well as vertically. Notably NO DIAGONALS. Utilising both the cargo connectors and the cargo manager you are able to create a functioning cargo network. However without inputs and outputs this system is useless. 

The Cargo Input

This is a cargo input, it features a blue pattern on its exterior. A cargo input functions almost exactly like a vacuum taking items from the machine it's placed on out into the cargo network. It is beneficial to look at it as an input to the cargo network rather than an input to the respective machines.  It functions on 3 key rules
What item / items is it filtering?
Is it functioning on Blacklist / Whitelist?
What channel is it operating on?
Firstly to interact with a cargo input node you need to rightclick it. This will in turn bring up this GUI.

Within this GUI is a set of controls on the right in a 2x2 square, an item input on the left in the shape of a 3x3 square known as the filter, and a 3x1 channel selector seen in the bottom right. The most important aspect of a cargo input is the 3x3 filter, this is where items are placed to determine how the network will operate. 



The Whitelist / Blacklist function is the primary method used to change the way items are filtered depending on what is placed in the filter. If in whitelist mode ONLY items matching the filter will be pulled into that channel. In blacklist mode any item EXCEPT what is in the filter is able to be imputed to that channel. 


In the case of these 2 settings it is generally good practice to toggle these whenever placing an input node. While not necessarily being mandatory for simple machine setups featuring 1:1 ratios of machines it is absolutely necessary for anything more complex than that and it is highly recommended it is done regardless of setup unless you know what you are doing.  




Channels are the final remaining aspect of this menu featuring 16 unique different options. Channels are used to determine where items will end up after being added to the system. If for example you set it to channel 2 as seen in the picture above items pulled from that input will traverse to the output/s on that channel.

The Cargo Output

An output looks like this. Identical in every way to the input but featuring an orange detail instead of blue. 

A cargo output operates far more simply than an input, simply, giving the option of which channel items will be deposited out of.  


In practice the combination of all the cargo items operates within a network like this

Items are taken out of the top-right chest and circulated back round through the system to the output node on the second bottom right chest. In this example the input node could be sorting specific items out of the initial chest after a mining run, separating items like diamonds, coal and emeralds from items like raw iron and copper.  


In a more complex example it looks something like this. 

