We are going to run through a setup scenario and do a "sort of" tutorial.  JAS is a spawning system, but it relies on being able to have control and some mods have their own system does not need JAS to intervene (like Twilight), and still others have so much to them that you need to turn off a lot and risk other issues.

Mods create a certain amount of randomness as they react with the other mods installed. JAS can be super reactive to other mods because it is attempting to take over all spawning which might not work well with a mod. In the case of Lycancites mobs, there are individual folders for the sets of mobs (like arctic, plains, etc), and there or other "SPECIAL EVENTS" that can create "SPECIAL" obstacles. 

In the end the combination of mods, the number of mods your using, and what mobs you want to turn off if any, or maybe you just want to use certain mobs, or better yet, you want to create so super special triggers. All this goes to making a "generic" set of config files almost impossible. Many variables even when using the same mods can give you different results. 

We are going to create one, but cite the reasoning itself behind our choices so you can see how certain choices can create vastly different config's even with the same mods installed. You will still understand the elements and their uses regardless. 

1) Starting inside the main folder of JAS we find the GlobalProperties.cfg. we find the line:
 "Generate Zero-Weight Spawn Entries": true   <----- depending on what your doing, you might not want mobs with a weight of zero to spawn. I set mine to false just to know my weights are accurate and keep other mods build in spawners from causing havoc, but again. your needs matter. 
It is something to know in case your having issues with spawns, esp the caps are not working right.

2) Now we go straight to the creaturetype.cfg.
