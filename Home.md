# VR Pair dance simulation baseline with network synchronization
This repository contains a prototype for dancing in VR with agents and remote users. The prototype uses the [Mirror library](https://github.com/MirrorNetworking/Mirror) for the synchronization of the poses. The agents use Motion Matching approach based on a [reference implementation by Daniel Holden](https://github.com/orangeduck/Motion-Matching.git) combined with a Ragdoll for physics interaction. Both users and agents use avatars by [ReadyPlayerMe](https://readyplayer.me/de). The agents are simulated on the server side. The client provides the option to use Vive Trackers in combination with an IK Rig to track the poses of the user.


The following figure shows the a sequence diagram of the initialization of the agents. 
![server_side_agent](https://user-images.githubusercontent.com/14311090/223424898-b55dfbc3-1a99-44c7-b53b-ad1005900f09.png)
