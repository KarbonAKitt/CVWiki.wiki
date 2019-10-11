### Disclaimer!
This page assumes you have already imported and linked all the assets in your project, and you are ready to create the final **.pak** file.

### Changing How UE4 Packages Files
* Before we can package our project, we need to change some settings in the Unreal Engine Editor.
* With your project open in the editor, find the _**Settings **_drop-down menu in the main window and select _**Project Settings...**_

![settings location](https://cdn.discordapp.com/attachments/113148557258657792/632089111213375488/unknown.png)

* This will open a new window where you will navigate to the _**Packaging**_ tab and find the _**Use Pak File**_ setting. By default, this item is checked, we will **uncheck** this box so that it is blank.

![pak setting](https://cdn.discordapp.com/attachments/113148557258657792/632086216631910400/unknown.png)

* Now we can close out of that sub-window, and package our project from the main window.

# Packaging Assets

* From the _**File**_ drop-down menu of the main window, mouse over _**Package Project**_ and then _**Windows**_ to open the final menu, and select _**Windows (64-bit)**_

![package menu](https://cdn.discordapp.com/attachments/113148557258657792/632088663429349386/unknown.png)

* A folder dialog will pop up for you to select the location of where you want the packaged files. We recommend creating a new folder to keep these files separate. Remember this location for a future step.

* After pressing _**OK**_ at the folder dialog, Unreal Engine will begin packaging your project files into **.uassets**. A popup will be displayed in the lower-right of the window while this is happening. **Do not** make changes to the project until this is complete.

![this can take a minute too](https://cdn.discordapp.com/attachments/113148557258657792/632090236507127809/unknown.png)

* When the process is complete, a new popup will be displayed in place of the old one telling you packaging is complete. 

![finally](https://cdn.discordapp.com/attachments/113148557258657792/632091215365668874/unknown.png)

* 