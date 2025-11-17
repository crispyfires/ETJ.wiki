## Troubleshooting:  


### Kodex Reports  

Thanks to our friend kyler45, there is a plugin included with the list called [Kodex](https://www.nexusmods.com/skyrimspecialedition/mods/157869) that allows us to run a report to see if there are added mods or mods not matching the list's expected outputs, to see if any of your files are out of date or possibly corrupted. To run it, open the MO2 Tools menu (the puzzle piece icon at the top) and select Generate Support Report:  

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/4dd8f2e2-94bc-4bd5-937e-090a99597c45" />  

Important: **DO NOT** select the "Golden" option, as this is meant for the author side, only.  

Reports will generate in the profile folder for your preferred profile:  

<img width="1875" height="1078" alt="image" src="https://github.com/user-attachments/assets/7eeb048b-23e6-40ba-a247-431e32b5cbf7" />  

Grab the .html file it generates and share it in the support channel on the Discord when asked.  


### Crashing  

If you are running into a repeatable crash, the team will need the logs from when the game crashes. Logs can be located in this folder in your Documents:  

<img width="1875" height="1078" alt="image" src="https://github.com/user-attachments/assets/735e5cdb-281a-4bbc-a258-a511c3dafe8f" />  

The file will always be a .log file that starts with "crash," as seen in the screenshot above. We will also need to know the context of when the game is crashing; think things like location, what you're doing, if you have followers, if you were casting a spell or had an AOE spell going, time of day if it's when entering a cell at a certain time but not others, etc. More or less, if you think it's pertinent, more info is better than less.  


### Landscape or Static Item Issues  

If you find landscape holes/seams or find floating/clipping/broken static items, the team will need some information from you so we can fix this in Creation Kit:  

- If the issue is a static item that is clearly just needing to be disabled, we will need a screenshot with the FormID so we can look the item up. Hit the ` key to launch the console, click on the offending item (or use your mouse wheel to scroll through until the item is what is clearly highlighted), then screenshot the whole window by hitting the Print Screen button.  

  It should look like this:  
  <img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/9878abe1-052e-4964-b9b1-43182e9f5dd0" />  
  

- If the issue is a landscape seam/hole, or is a static object that needs to be adjusted instead of disabled, we will need a little more information than that. [This video by biggie_boss](https://www.youtube.com/watch?v=bLibtlmBgRw) shows how to find the plugin information for a cell your character is in; we will need all plugins affecting the cell so we can recreate it in Creation Kit and generate a patch for the issue.  

  The screenshot for these issues should look like this:
  <img width="1211" height="686" alt="image" src="https://github.com/user-attachments/assets/97d0f73e-5091-47b0-877a-751f76a6c07f" />  


### Performance Improvements  

There are a few options to improve performance on the list:  

- Install the performance LODs [from the Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/154704). Place these below the standard DynDOLOD Outputs in the left pane, then enable them and disable the old ones.  

- The list has the most up-to-date [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230); the .toml file can be edited to enable/disable tweaks and memory fixes based on your PC. That file can be found in the below folder:  

  <img width="1875" height="1078" alt="image" src="https://github.com/user-attachments/assets/d52e1622-2d3a-4773-952a-4032408f6feb" />  

- [Papyrus Tweaks NG](https://www.nexusmods.com/skyrimspecialedition/mods/77779) changes some of the ways scripting and memory stuff works, can be tweaked to allow more or less speed on scripting calls as your PC will tolerate. You can find the ini in the below folder:

  <img width="1875" height="1078" alt="image" src="https://github.com/user-attachments/assets/a2647972-1d56-4ee5-9be0-40173b16fbfc" />  
  

- [VRAMr](https://www.nexusmods.com/skyrimspecialedition/mods/90557) is also included with the list if you want to use it to knock down VRAM usage from the textures the list uses. I highly recommend re-running all outputs AFTER Synthesis if you use VRAMr.


### Re-Running Outputs  

You may need to re-run outputs from time-to-time: broken install, rule 11 additions, maybe you've got a better rig than me and want better DynDOLOD outputs. Our friends at The Modding Bordello [have put together a comprehensive guide](https://github.com/HerrSchtevie/Scrolls-of-Schtevie/wiki/SOS-Tool-Running-Guide) that they've kindly allowed us permission to link to that breaks down all of the tools you may need to mess with. I always recommend keeping the outputs in the order shown below:  

<img width="454" height="370" alt="image" src="https://github.com/user-attachments/assets/d002f175-3855-4f16-83e9-a1eb069eea2c" />  

Additionally, if you re-run Synthesis, you may need to re-forward changes from the ElderTeej Master Patch into Synthesis to maintain landscape fixes the team has already identified and fixed.  

You will need to open xEdit:  
<img width="2560" height="1400" alt="image" src="https://github.com/user-attachments/assets/37547c88-20d0-44f0-8438-718a3991dcfa" />  

Hit Ok on the Plugin Selection screen, then make sure not to select anything on the Mod Groups screen. Scroll down to the ElderTeej Master Patch (all the way toward the bottom) and expand it to get into the Worldspaces, as pictured:  

<img width="2092" height="1150" alt="image" src="https://github.com/user-attachments/assets/6c4c38dd-4d8e-491f-acd5-a253943cf501" />  


From here, you can expand every worldspace edit in the patch; you are looking for the "Landscape" entry to look like below:  

<img width="2092" height="1150" alt="image" src="https://github.com/user-attachments/assets/2f7e228d-cbd2-459b-a841-f7cbadc47bda" />  


If the word "Landscape" is red, you will need to drag the column that says "ElderTeej Master Patch.esp" at the top over the column that says "Synthesis.esp." Once you have confirmed that all landscape edits from the master patch are the winning values, exit xEdit and save when prompted. This process is applicable for **any** time you run Synthesis.  

