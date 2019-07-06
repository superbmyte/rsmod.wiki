# RSmod Project structure

I recommend changing your project view to `Packages` and then focus on the packages which end in `main` particularly `game.main`, `game.plugins.main`, and possibly `net.main` if you're interested in needing to implement a packet.

- #### game.main
- #### game.plugins.main
- #### net.main

as for how it works packets and their structure are defined in the packets.yml file and are associated to their implementing Message class

most Messages have a unique Encoder which manages the details of a Message/Packet Object and is registered to the EncoderSet

from there much of the content system is handled through the plugin system and extending the functionalities of the models with some very handy functions in KotlinPlugin for spawning and such and the command.plugin.kts which you can use for commands sent from the client prepended with :: and carryout testing much of the already implemented system of RSmod
