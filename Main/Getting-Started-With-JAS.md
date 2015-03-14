# Introduction(not complete)
Current Version - JAS 0.13.5 
                  MC version 1.6+(1.6.0-1.6.4)
                  Recommended Forge version .1.965
 
 Let me start out by stating that JAS is a POWERFUL mob spawning tool that can be as simple, or as complicated as the user wants it to be. Depending on what your trying to do with it, you can be done setting it up in as little as 20 minutes. On the flip side, you could use some of the advanced abilities of JAS to tweak your spawns and literally spend DAYS setting your world up. 

 JAS is VERY compatible with most mods and most likely, since your here, you have more than one mod that
add mobs and probably biomes to your worlds. With that in mind, I am going to go with the assumption that you have all the correct versions of all the correct mods you are using and they are compatible with the version of Minecraft and forge listed above.

 A few points to poke you with before we get started.
A.)This is playable "out of the box" so to speak, but you WILL find spawns are not what you want/are used to. 

B.)You CAN use JAS along with other spawn controllers(although some cause major issues), but I do not recommend it. It is FAR easier to get 
 JAS under control if it is the only spawn controller. 

C.)Different Mods handle spawns in different ways. If you have many mob mods, expect to spend a little time adjusting your mobs spawn settings

D.) 

## Setting up your new JAS world 
 I will recommend that before you add JAS to an existing world, you should create a NEW profile in Minecrafts launcher. In the "Profile Editor" window you should change the following-

1. Game Directory - Defaults to -->"C:\Users\Nozgo\AppData\Roaming\.minecraft"
                    Change to   -->"C:\Users\Nozgo\AppData\Roaming\.minecraft2" or .minecraftTEST(Or any name you choose. It will create the folder
					for you) to test things out.

2. Launcher Visibility - Check the box for this and choose "Keep The Launcher Open" from the drop down menu.
This will allow you to switch over to the "Development Console" Tab in the launcher and look at the log messages explaining what is happening in your
 world. Such as "JAS is spawning blah blah MONSTER from blah blah mod at blah blah coordinates". 

3.  Use Version - In the Drop down Menu scroll down to find your 1.6.4-Forge9.11.1.965 and select it. This starts your world with the correct version 
of Minecraft and Forge.

4.  JVM Arguments - I highly recommend allocating roughly half your system RAM here. Where it says -Xmx1G change the "1" to 2 if you have 4gb ram,4 if you have 8. This is definitely OPTIONAL and only for performance.

      Now, SAVE your profile and click PLAY to log into Minecraft. Once in, verify the correct version of MC and forge, then quit to exit and close 
	  Minecraft. Now copy all your mods(including JAS) into the mods folder in your new directory which should be directly under your original .minecraft
	  folder. Start Minecraft again, choose your new profile, and PLAY. Once in, click on the MODS button and verify all your mods have installed. You
	  now have a clean slate, in a completely separate Minecraft base install folder. Anything you do/change/screw up in this profile will in no way mess
	  up your original Minecraft set-up or save games. 

      You will notice right away that your world starts with no entities at all. Shortly(maybe 10-20 seconds?) you will notice creatures, ambients, and 
	  monsters appearing. That is JAS hard at work filling your world. If you look over at your Minecraft launcher you will see all the messages from the
	  game populating the world and see what is spawning, where it is spawning, and what mod it is from.   The more Mods you have installed, the more work
	  you have ahead of you.

      I highly recommend logging in to a new world and exploring in creative mode, pausing to watch the spawns happening in different biomes and keep track
	  of what is going on. This is where you start to understand the depth of what is ahead of you as far as config changes go and it becomes personal 
	  preference as to what you need to change for your worlds. The more Mods you have installed, the more work you have ahead of you.

These are the steps I took from here - 
*     1.Grab a drink(coffee/highly caffinated soda), snack, and if needed a fresh pack of smokes
*     2.Go to the bathroom and empty what needs emptied
*     3.log into your new world (without having made any config changes to start)
*     4.locate something you want changed
*     5.Document change wanted(or several changes)
*     6.research on the wiki how to make the change
*     7.Get confused on how to actually implement the change
*     8.Research more on the wiki
*     9.read through the forums to see if someone else has inquired about this type of change
*    10.If all else fails and you feel lost, post your question on the forums
*    11.Document the exact change to code needed and what particular config file/lines it is located
*    12.log out, make the change to your configs as needed
*    13.log back in to verify the change worked the way you intended 
*    14.Document that you made the change
*    15.Rinse and repeat as many times as needed.

   I Highly recommend keeping a txt document somewhere handy that lists what changes you want to make, what changes you have made, and where in the configs
   you made them. That will help you A LOT later. 

  This particular "Getting Started" segment of the documentation was simply to get your feet planted firmly enough for you to push off on your journey. I have
  not touched on ANY of the changes you could make and I did that on purpose. There are MANY pages here on the wiki, and MANY forum posts that answer most of 
  the questions you will ask. I will be going through the wiki and seeing if there are any "gap closer", or "dot connector" pages I could write to help out. For
  now this should get you pointed in the right direction. I hope it was both informative and helpful. 