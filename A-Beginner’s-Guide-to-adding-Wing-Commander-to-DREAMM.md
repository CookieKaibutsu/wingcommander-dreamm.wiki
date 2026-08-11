DREAMM is an emulator for IBM PC-compatible hardware and the FM Towns by [Aaron Giles](https://dreamm.aarongiles.com/).  
The emulator was originally written to support LucasArts games, but it is now capable of supporting other games.  
Games can be added to DREAMM by writing .dreamm files in plain text. These files can be compiled into packs and then added to DREAMM via its interface.  
The most recent release is 4.0, but for the ability to add packs and more compatibility, you will need the most recent development build available from [Discord](https://discord.gg/MABzJBWj7W).  

This guide is aimed at the absolute beginner who wishes to add the Wing Commander Series pack to DREAMM.  
For a more detailed guide to V4.0, please see the [DREAMM website](https://dreamm.aarongiles.com/docs/v40/#intro-games)
***

Upon starting DREAMM for the first time, the user is invited to add new games.  
As the primary focus was on LucasArts games, it is necessary to first add one of their games.  
You can add a demo from websites such as [The International House of Mojo](https://mixnmojo.com/dreamm-demos/) to get started.


It is possible to add games from disk images, loose files within folders, CD images, and mounted CDs, etc.  
Large compressed CD images can take a long time to process, so it is recommended to decompress any such images before adding them.  

It is also possible to add your existing games from their respective directories, but please note that saved games will not be transferred.  

In this example, a demo for Day of the Tentacle has been added by dragging the necessary files onto the DREAMM interface. 

<img width="400" height="320" alt="New Installation" src="https://github.com/user-attachments/assets/0a85aa70-f68e-48d6-9056-bf048934934e" />
<img width="400" height="320" alt="Day of the Tentacle" src="https://github.com/user-attachments/assets/30062b85-9fb8-432b-a4d2-8a412c7f41b9" />


***

Having added a LucasArts demo, we can now add the Wing Commander Series pack. 
Click on the cog icon at the top left and then on _Manage DREAMMpacks_.  
(If it is not visible, you will need to click the × to the top right to exit from the current game.)  
<br />
Now drag the dreammpack file onto the DREAMM interface and select Install Pack.  
If successful, you will be told you now have two DREAMMpacks installed.  
  
<img width="400" height="320" alt="Managing packs" src="https://github.com/user-attachments/assets/c7164832-857a-4611-acff-68df8448a1c0" />
<img width="400" height="320" alt="Added pack" src="https://github.com/user-attachments/assets/10989c79-69aa-44a8-975d-b054d21c322c" />

***


To verify the installation, we can add the non-interactive Wing Commander demo. If successful, the demo will appear as shown in the second image.  
  
<img width="400" height="320" alt="Add the demo" src="https://github.com/user-attachments/assets/f5a15725-070e-4753-88f3-4c629b6d9ec4" />
<img width="400" height="320" alt="Demo added" src="https://github.com/user-attachments/assets/6c45ec1a-dc74-4489-96af-7bc09dcb9a9e" />

***


Now let’s try adding the Deluxe CD release.  
As shown at the bottom right, DREAMM has found four matches within the data on the CD.  
This is because DREAMM recognises not only the Deluxe CD edition as a whole but also its constituent parts, i.e. the standard game and its Secret Missions addons.  
The Deluxe CD edition already includes the Secret Missions addons and so they cannot be added.  

<img width="400" height="320" alt="Adding the Deluxe CD" src="https://github.com/user-attachments/assets/1b6b8ae1-9969-4e6b-9448-6e5c47ee1311" />
<img width="400" height="320" alt="Finding Secret Missions 2" src="https://github.com/user-attachments/assets/8cc211a8-7c39-4953-86e5-c2cfe45c74d7" />

***


Now that the Deluxe CD has been added, we can take a look at the options available.  
Clicking on Main Game / Secret Missions brings up the dialogue box shown in the second image.  
Because the Deluxe CD edition includes both Secret Missions packs, both are immediately available together with the option to transfer pilots.  

<img width="400" height="320" alt="Deluxe CD" src="https://github.com/user-attachments/assets/def21df1-23b3-4bab-bf23-7a2f59cf956d" />
<img width="400" height="320" alt="Program" src="https://github.com/user-attachments/assets/a729e883-ee1c-45ef-86c7-78afc56b5d86" />

***


The graphics modes available to us are Tandy, EGA, and VGA.  
Please note that when installing from floppy disk, the user must decide not only which graphics option to choose, but also whether the files should be packed (to save space) or unpacked (to save time).   
The three audio options are PC Speaker, AdLib, and Roland MT-32 (if available to you).  

<img width="400" height="320" alt="Graphics" src="https://github.com/user-attachments/assets/a905da1b-7593-4b7c-9170-57fe008c072e" />
<img width="400" height="320" alt="Audio" src="https://github.com/user-attachments/assets/05d838f9-72a0-4d13-8bfe-83a3ef252316" />

***


The Debug Mode has been added for those who wish to avail of it.  
Within DREAMM’s Advanced menu, there is an option to change the CPU speed.  
The default value for Wing Commander has been set to 20MHz 386SX, but the user can change this if they feel this is unsuitable.  

<img width="400" height="320" alt="Debug" src="https://github.com/user-attachments/assets/ef0bfd6c-93ec-4760-9dbb-c145ae759ad6" />
<img width="400" height="320" alt="Speed" src="https://github.com/user-attachments/assets/8ec738c1-3c12-464a-b7a3-389ddb6f351c" />

***


Now let’s look at how to add floppy disk-based games. Adding vB2.6 will result in the following two options.  
In the first image, we are told that DREAMM has found the installation program and invites us to run it.  
In the second image, we are told that the VGA version with packed graphics has been found.  This is because all of the necessary files for this version happen to be present on the disks.  It is only if the user wants to either unpack the files or install EGA or Tandy graphics that the installer would have to be run.  

<img width="400" height="320" alt="Floppy disk installer" src="https://github.com/user-attachments/assets/cc2d1368-4b42-4c4b-bcf0-3c4a965bd9b1" />
<img width="400" height="320" alt="Packed VGA" src="https://github.com/user-attachments/assets/37ff3dd5-f8cb-4e8c-b347-a9838faeef8a" />

***


Let’s look at using the installer to add the unpacked VGA version. The game should be installed to C:\WING, so ensure this is correct.  
Choose _Save Time_ for unpacked graphics.  

<img width="400" height="222" alt="Drive C" src="https://github.com/user-attachments/assets/984d0d90-acbb-4770-96f7-3ccc8d72bb62" />
<img width="400" height="222" alt="Save Time" src="https://github.com/user-attachments/assets/0ff1c31f-b1f1-42c3-a6ed-8556f7548b44" />

***


For the graphics mode, we need to select VGA, but the audio selection doesn’t matter in this case.  
All of the drivers are installed regardless of what is chosen.  

<img width="400" height="222" alt="Select VGA" src="https://github.com/user-attachments/assets/915e61d3-9413-49db-b769-e74580205781" />
<img width="400" height="222" alt="Select Audio" src="https://github.com/user-attachments/assets/067b1685-8430-4e18-b3ca-7af98075526a" />

***


Once the installer has finished, the game will appear alongside the Deluxe CD.  
(One quirk of the installation process is that, because the packed VGA version’s files are available, DREAMM will automatically install it even if not asked to.)  
Now let’s add the first Secret Missions pack. The pack must be dragged onto the appropriate game for it to match.  
Click on _Upgrade This Game_ to run the installer.  

<img width="400" height="222" alt="Installer running" src="https://github.com/user-attachments/assets/4f3474c7-e529-48ae-9d5c-d572e6fae620" />
<img width="400" height="320" alt="Found Secret Missions" src="https://github.com/user-attachments/assets/70bab5b7-7515-4279-8a9c-2ca4a8791dff" />

***


It is extremely important to choose the exact same graphics options as the existing game.
Failure to do so will likely result in the installed game being deleted.  
In this instance, we again choose _Save Time_ and VGA graphics.  

<img width="400" height="222" alt="Secret Missions Save Time" src="https://github.com/user-attachments/assets/c45a904f-0908-418d-ab4d-39f4ee92530f" />
<img width="400" height="222" alt="Secret Missions Select VGA" src="https://github.com/user-attachments/assets/9a13eb01-1d6f-46ee-b97a-9532071d9ced" />

***


Once the installation is complete, the game should appear as follows.  
With the added installation of the Secret Missions, the option to choose to transfer pilots becomes available automatically.   

<img width="400" height="320" alt="Added Secret Missions" src="https://github.com/user-attachments/assets/a6cef90d-c533-46d8-ba8a-add69a48ee86" />
<img width="400" height="320" alt="Secret Missions option" src="https://github.com/user-attachments/assets/05da5f17-f2e2-42bb-88a0-3c3a9a93d149" />
