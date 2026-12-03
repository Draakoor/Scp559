# SCP-559

Remember the funny cake that makes the people small and change the players voice from the christmas updates? Well, its here in a plugin, for everyone!

## Install Instructions
- Download EXILED (https://github.com/ExMod-Team/EXILED).
- Install [ProjectMER 2026.7.6.1](https://github.com/Michal78900/ProjectMER/releases/tag/2026.7.6.1).
- Extract the [SCP-559 2.1.1 release](https://github.com/Draakoor/Scp559/releases/tag/v2.1.1).
- Merge `EXILED/` into the EXILED configuration root and `LabAPI/` into the SCP Secret Laboratory LabAPI root. Restart the server.

## Configuration
To load correctly the schematic, the plugin needs the SpawnPoints config to be setted up to specific RoomTypes and local positions inside rooms.
You can find all the RoomTypes in the EXILED discord.

To get the local positions, with a plugin you need to do `Room.Get(YourRoomType).GameObject.transform.TransformPoint(x, y, z);`
Or just use the tool I left inside the plugin with a command called roompoint.  
Example:  
spawn_points:  
      Lcz330:  
        x: 135.802  
        y: 1.278857  
        z: 62.9407  

## Default Model Preview
![image](https://github.com/user-attachments/assets/fef04287-f8fc-4b56-94a6-3759fe68dd63)  

Thanks to [xNexusACS](https://github.com/xNexusACS/SCP-559) and [Kyle's Projekt](https://github.com/Kyle-s-Project/SCP-559) for the original/edited source.


## 2.1.1 compatibility update

Updated for SCP:SL 14.2.9 / EXILED 9.15.3 / ProjectMER 2026.7.6.1. [Download 2.1.1](https://github.com/Draakoor/Scp559/releases/tag/v2.1.1). See [BUILD.md](BUILD.md) for reproducible build and installation steps.
