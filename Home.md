Welcome to the I-3030_V4 wiki!
![Beauty](https://user-images.githubusercontent.com/19552013/225321324-c0fda6ed-b488-47fe-b5d2-d85c10044faa.png)


**What is this?**
A open sourced, heavy duty Cartesian FDM/FFF 3D Printer, with printing volume of 200x300x200. It uses easy to source top shelf quality components which when put together into a single machine - allows its users to enjoy automatic bed leveling, WiFi connectivity and an overall friendly development platform and a reliable daily driver.

 

Above all - it is an experimentation orientated platform meant for the advanced maker or a printing shop.

**Why have I built it?**
Multiple reasons evolving over the years.

Started as a personal challenge:
It started with our engineering manager coming back from a trip to china with a gen1 ultimaker replica that needed a lot of work to integrate for daily R&D use.

Then matured to wanting to understand the whole machine and “You can’t fully understand it until you’ve built it”

Then after building a i3 clone, moved on to redesigning and replacing all of its parts.

Kept going as a personal R&D project:
Then, eventually when there were no original parts left besides the chassis - I went ahead and redesigned that too using 3030I extrusions, giving birth to the first iteration of the I-3030 (V1).

Solved actual problems:
Evolved into an OS project that attempts to solve for the biggest grievances of 3D printer reliability, serviceability and repeatability.
aka send and forget, aka no more stress for the first layer, aka no more bed adhesion problems.


Fast forward three years, enter the I-3030 V4; A 12V, 32bit web enabled, self calibrating FDM 3D Printer that can be sourced by anyone with access to web and post.

**Why now?**

1) - I think it’s ready to meet the world. 
Design has matured over the last three years: and now it has become a great development platform as well as a super robust daily driver, which I would like to share with the world. 

Around six months ago I decided that it was time to put all the leanings and improvements into one neat package that I can share with the world, and the only way to do that neatly was to redo the whole thing from the bottom up.

2) - The quality level of the available off-the-shelf components has reached a point where it doesn’t really make sense to commit to a single printer manufacturer and an excellent machine can be sourced from wildly available retail sellers. Why wait for the next model to give you wifi interface when Duet have had this for years now?

Why hassle with klipper, when there’s an accessible and user friendly package that has it all? 

Come in I-3030 Mk4, a design that was only made possible thanks to the enormous contributions of the 3D printing industry and its community to open source.



==========



I have been optimizing this design for the last three years, meaning that each component in this machine was tested and reiterated on heavily, all the while improving the user experience and optimizing the automation processes needed for a stress free operation on the human side of things.

**Standing on the shoulders of giants**

Standing on the shoulders of giants I feel honored to give a shout-out to all the wonderful and creative minds that inspired me to create this project by the means of their own creative work and development:
 
The chassis was inspired by no other than Josef Prusa’s i3 [(prusa3d.com](https://www.prusa3d.com/)).
Never could afford to buy the original, but did learn a lot from their design iterations.

The high standard of user experience in forms of Wifi connectivity, responsive web interface and all the automation greatness of reprapfirmware3 was made possible by the fine folks of [Duet3D.com](http://duet3d.com/) and dc42 in particular. The difference in user experience of the duet wifi/rrf3 compared to ramps/marlin2 is the difference between macOS 13 and DOS 4.0.


The probing automation and auto leveling was made easy by the amazing development of the V2 Piezo-Orion by Idris from [PrecisionPiezo.co.uk](http://precisionpiezo.co.uk/) .
This is the magic component that makes your nozzle into a Z probe with 0 offsets.


The impeccable printing quality and the low mass extruder are made possible by the great people at [bondtech.se](https://www.bondtech.se/) who released a close-to-perfect extruder for FDM printing - the Bondtech LGX. Couldn’t be happier coming from Titan+V6.

[Buildtak](https://www.prusa3d.com/page/prusaslicer_424/) made pre, and post print servicing a breeze and the user experience would not be the same without their brilliant contributions of flexible and removable printing surfaces.

[Phaetus Dragon HF](https://www.phaetus.com/) was the V7 we never got from [e3d-online.com](https://e3d-online.com/), and was chosen for its significantly improved rigidity compared to the Titan + V6, as well as impeccable performance and easier nozzle replacements in comparison. The V6’s groove would come loose after a month of constant bed probing, which would lead to extruder leaks.


All the slicer bells and whistles were made possible by [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/) Team and [Cura](https://ultimaker.com/software/ultimaker-cura)’s contributions to open source and humanity.

I  could properly design, model and share this project only because Dassault introduced an affordable [Maker’s license for Solidworks2022/2023](https://www.solidworks.com/solution/3dexperience-solidworks-makers).

**What's the future of this project?**

I plant to keep releasing updates for this machine in the foreseeable future, based on needs or new feature additions.