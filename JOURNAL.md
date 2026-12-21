# voice_memory

## Entry 1: August 30
Today I researched all the components I'll need for my project as far as I could. This project focuses on serving me and not anyone else, so some features that were unnecessary to me are excluded. I created a list of components I'll need, with the exact models for those that are very important, and a few parts, like the resistors, are not yet decided, as calculations need to be done.
![notes](images/Aug30Notes.jpeg)
**total time spent: 1.0 hours**

## Entry 2: September 5
Today, first of all, I assigned all the components to their GPIO pins in my microcontroller (which, btw, I changed from the previous entry as I found one which was better for my use case) and calculated the battery, power and other necessary things that I need to calculate. I specified the aim for the dimensions of my final project, i.e 70x45x20mm. I also decided to use a buck-boost converter to achieve constant current in my power. Then I went on to create a rough diagram of how I want my PCB to look. As I was researching this, I found the Espressif docs and, while reading them, I learned my GPIO pins were set wrong, so I fixed them. Now I was a little clearer about my battery and charger, so I decided to create the BOM(all materials I would need as of now). The list is a rough draft for me, just so I can get an idea. That's it for today. I'll probably do the next entry after a few days because of my midterms, but let's see what happens.
![notes](images/gpioTry1_Sept5.jpeg)
![notes](images/consumption_Sept5.jpeg)
![notes](images/finalList_Sept5.jpeg)
**total time spent: 2.0 hours**

## Entry 3: September 8
To be honest with you guys I had been doing my research with AI. Not all but a bit. And it led me down a wrong path, today I sat with clarity and I saw what the hell is this complex shit I have been doing which makes no sense. This was supposed to be cheap and easily built by anyone who does not even have a freaking idea about hardware. So i said scratch all that, i'm doing this all again. So there I was back to square 1. I did my reasearch again this time without absolutely any AI(not too Gemini on that AI search). I took inspirations from many place and the one I liked the most was Pocket. I clearly defined my new components which are- an ESP32S3, a switch, battery and a mic. No other bs. I created the schematics(finding the right footprints was very hard). I did not find the symbol for the mic so i used 1x2 connector for that and 1x6 for a battery. Then I made the PCB(which I changed two times because i made the wrong size of rectangle in edge.cuts) and arranged the parts in their places. I had already used up my 4.5 hrs so I decided that I'll do the wirings/routings and silkscreen tomorrow.(Or god knows when)
![images](images/componentsOnCAD.png)
![images](images/closeUpComponent.png)
![images](images/firstWiringTry.png)
![images](images/finalWiring.png)
![images](images/footprintAssignment.png)
![images](images/firstPCB.png)
![images](images/finalPCB.png)
**total time spent: 4.5 hours**

## Entry 4: 20 December
So I'm back to this project after a really long time. Now the essentials were in but i missed out a major point. i wanted the design of the project in a way such that the intuitive placement would be camera facing the front. having a pcb was clearly against it because the camera would face up. so i put on my tinkering hat and i realised if i attached all the connections using wires without a pcb i'll have much more freedom over placement. so i kept that as an option too. it was already night i went on to sleep and took my toothbrush and an idea hit me(seems like a movie story but trust me). i explained my idea to gemini so it can give me an image so that i can give my idea a visual form. the image is uploaded. i think the image has accomplished what i wanted but the mcu is pretty deformed and all so i'll have to actually build it in onshape which i'll do now. also im switching the mcu to esp32-s3-sense because i'll get a mic and camera both in it without a seperate module.
![image](images/pebbleDesign.png)
**total time spent: 2.0 hours**

## Entry 5: 21 December
Beholdd the great lockk in. btw i went to watch doomsday today and it was soo peak. so back to the topic, i did so much on the enclosure today. i woke up around 7(idk how so early) and worked till 11:30(i had my movie at 12). firstly i had focused on arranging all the pieces in the correct place on top of a sketch of a random sized rectangle. i shrinked the rectangle to its maximum potential to get the smallest possible size. after that i created the wall on four sized in which i had to take deep care of tolerances, so i kept an extra distance of 0.2mm between every touching part. i also cut out holes for camera and mic. the mic of hard to figure out because the 3d model did not have a mic module by default so i had to guess it. i created a cap and lip for tact switch. then i created a bottom cover where i also used the snap fit thingy to connect the bottom case and upper. i also removed from the bottom cover to create a fingernail space to pull the cover apart to open the box. all images of the cad are linked.(quick note, i added some more adjustments worth half an hour but i'll just not include the time. also the stl and step for v1 are noww includedd)
![images](images/bottomWithLid.png)
![images](images/right.png)
![images](images/side.png)
![images](images/angled.png)
![images](images/bottomWithoutLid.png)
**total time spent: 4.5 hours**
