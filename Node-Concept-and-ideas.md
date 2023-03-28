# Nodes ⚫  
On our network, there exist a multitudes of nodes that are connected to each other via links and have their own way of acting. 
To be able to use the network the player has to understand how they work by trial and error. The overall goal is to go from the source node to the destination node, which could have an unknown location. 

## Types
### Actor Nodes :
Actor nodes are 
* the **Source**, from where you send your packet on the network.
* the **Destination**, where your packet must go to fullfill its transmittion.
* **Attacker**, a malicious npc that tries to get your packet to access it's content or wants to impersonate you.

### Hardware Nodes : 
Hardware nodes are nodes that interact with your packet header to help it get to it's destination. Some are usefull and give you information about the network, and some just do what their function tells them to do. Here are some examples of Hardware nodes and what they do:
* Dead node : gets your packet but doesn't do anything with it, thus ending your packet journey.
* DNS (Domain Name System) : gets your packet and tells you which node is your destination on the network if you give it the right parameters.
* Logic node : gets your packet and sends it to another node following it's internal logic. this is the main type of node that you have to understand to navigate trough the network. ex: revert node that just sends the packet where it comes from.
* Filtering node: lets your packet traverse it if a condition is met (like a header, or else).
* Portal Node: acts like a VPN to teleport you somewhere else, removing the source information (helpful against attackers).
* Busy Node: multiple signals coming through here, thus the heavy traffic slows it down 