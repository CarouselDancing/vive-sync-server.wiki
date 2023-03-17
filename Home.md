# VR Pair dance simulation baseline with network synchronization
This repository contains a prototype for dancing in VR with agents and remote users. The prototype uses the [Mirror library](https://github.com/MirrorNetworking/Mirror) for the synchronization of the poses. In the course of the project the network library will be extended or replaced with a custom protocol. Both users and agents use avatars by [ReadyPlayerMe](https://readyplayer.me/de). The agents are simulated on the server side. The client provides the option to use Vive Trackers in combination with an IK Rig to track the poses of the user. In the course of the project it is planned to use markerless tracking.

![vr_dance_overview](https://user-images.githubusercontent.com/14311090/225950619-52d30faa-ae56-4b24-aed9-38f5fdf0c140.png)



There are separate repositories for the client and server with common dependencies as submodules:
![dependencies](https://user-images.githubusercontent.com/14311090/223436632-5b5f40c9-e66f-4cdb-9e9e-7e365ec6b8a1.png)
The NetworkAvatar submodule contains the NetworkBehavior implementation for avatars and agents. The FigureGenerator submodule contains functions for the generation of Ragdolls. The BaselineAgent submodule wraps the MotionMatching controller with basic control logic. Only the client project uses OpenXR as dependency for VR. The server build can also be used to join as observer client to a session without spawning a user avatar.

The repositories contain download scripts for the motion data and the worlds. Worlds are loaded using asset bundles located in the StreamingAssets folder. Currently only one world is available: 
https://github.com/CarouselDancing/plantworld

The asset bundles format was chosen so worlds could be downloaded dynamically from a REST service. This was, however, not yet implemented. Instead the Resources directory contains an "assetDatabase.json" file that lists the world files.

The architecture enables multiple users to connect to the same server and interact with multiple agents. 
![communication](https://user-images.githubusercontent.com/14311090/223430056-cec5b2eb-3a85-4bdd-965c-921ad000095a.png)
