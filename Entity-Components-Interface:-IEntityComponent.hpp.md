Each [GameObject](https://github.com/SimonNitzsche/LUReborn-Server-3.0/wiki/Entity:-GameObject.hpp) requires components to work. Components are what defines what the object is. A list of datamined components can be found on this [enum](https://github.com/SimonNitzsche/LUReborn-Server-3.0/wiki/Enums:-EComponents.hpp). This interface is used as a superclass for each implemented component.

### Methods
* Serialize
  * Return Type: `void`
  * Input Types: `RakNet::BitStream*` factory, `ReplicaTypes::PacketTypes` packetType
  * Comment: Used to write required information about this component into a packet.
* Update
  * Return Type: `void`
  * Comment: Updates the component.