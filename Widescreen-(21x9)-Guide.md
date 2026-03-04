## Version
The specific instructions below apply to ElderTeej v4.x.  

# Instructions
ElderTeej ships configured for 16x9 format, but includes optional mods for 21x9 support.  Follow the instructions below to enable 21x9 resolution.

## Windows Screen Scaling
If not running Windows, skip this section.

Most users of large scaling monitors enable Screen Scaling in Windows.  This can be found by right clicking the desktop > Display Settings > Scale.  For example, on my 21x9 monitor running 3440x1440 my screen scaling setting is 125%.  Windows will often apply screen scaling to Skryim also causing the screen to look improperly squished or stretched.  The first order of business is to disable screen scaling for the SkyrimSE.exe included in ElderTeej:

1. Open MO2 from ElderTeej
2. On the line of icons above the left side mod list, click on the folder icon > Open Instance Folder (this will open to your ElderTeej install folder)
3. Open the Stock Game folder
4. Right Click SkyrimSE.exe > Properties
5. On the Properties screen, click on the Compatibility tab
6. Click the high DPI settings button
7. Under High DPI scaling override section, check the box "Override high DPI scaling behavior" then select "Application" in the dropdown.
8. Click OK to close, then OK again to close Properties.  Close the Stock Game folder.

## Enable Optional Mods for 21x9 Support

1. Open MO2 from ElderTeej
2. Under the UI section, expand User Interface
3. Uncheck "STB Widgets 16x9" and Check "STB Widgets 21x9"
4. Uncheck "Norden UI 16x9" and Check "Norden UI 21x9"
5. Uncheck "Main Menu Compendium - Randomizer (16-9)" and Check "Main Menu Compendium - Randomizer (21-9)"
6. Uncheck "Lore-Friendly Load Screen Compendium (16-9) (4K)" and Check "Lore-Friendly Load Screen Compendium (21-9) (4K)"