The agents use Motion Matching approach based on a [reference implementation by Daniel Holden](https://github.com/orangeduck/Motion-Matching.git) combined with a Ragdoll for physics interaction on the upper body. 

![mm_overview_v2](https://user-images.githubusercontent.com/14311090/225107091-a3b2650c-652c-4002-ad05-73214f757b77.png)

A demo of the motion matching can be found here: https://github.com/CarouselDancing/motion-matching-demo


The following figure shows the integration of motion matching in the server side agent loop as data-driven animation controller.
![server_side_loop](https://user-images.githubusercontent.com/14311090/223432467-c49167e3-036f-43ed-8cb4-24fc19bc8cbd.png)


The following figure shows a sequence diagram of the initialization of one agent using motion matching and a ReadyPlayerMe avatar. 
![server_side_agent](https://user-images.githubusercontent.com/14311090/223424898-b55dfbc3-1a99-44c7-b53b-ad1005900f09.png)