### Disclaimer!
This page assumes you have already imported and linked all the assets in your project, and you are ready to create the final **.pak** file. **Make sure all your assets in unreal editor are saved before continuing!**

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

# Prepping Folders for the .pak
* Create a new folder somewhere safe and separate, name it with the name you want your **.pak** file to be, for example, `MyIronPipeMod`.
* Inside this folder, create a new folder named `CodeVein`.

![No spaces!](https://cdn.discordapp.com/attachments/113148557258657792/632095921215373372/unknown.png)

* Now, navigate to the folder you selected for packaging from the previous step in your file browser.
* Unreal Engine Editor will have generated a _**WindowsNoEditor**_ folder here, and several folders and files inside that.
*One of the folders there has the same name as your Unreal Engine project, and contains a `Content` folder.
* Copy that `Content` folder from the project folder to inside the `CodeVein` folder you just created elsewhere.

![CTRL+C, CTRL+V](https://cdn.discordapp.com/attachments/113148557258657792/632097500828008458/unknown.png)

* Now, here you will have to make note of the files you actually want changed. The `Content` folder you just copied over has all of the files in your unreal project, the important ones, and the dummy-placeholder-reference ones.
* Unless you want to overwrite the game's version of a file with a non functional dummy one, you will need to **delete** those files from your `Content` folder.
* Say you have a mod that only changes something's model, but doesn't change the materials or textures. You will want to delete everything from the `Content` folder except for that model so nothing else gets replaced. That means delete all the materials, material instances, skeletons, textures, and physics assets that may be in those folders. They've done their job, Unreal Engine Editor created all the linking when you packaged the files, and they are no longer needed and **will** cause problems if left.
* A single file may have turned into two or three files with different extensions. Treat them as if they were one file. If you want to keep `SK_IronPipe` and it turned into `SK_IronPipe.uasset` and `SK_IronPipe.uexp`, keep both files.
* Seriously, delete anything you don't want replaced.

# Creating the .pak
* (For the final step, you will need **unrealpak-bundle.zip**, which can be downloaded by clicking here.)[https://github.com/KarbonAKitt/CVWiki/blob/master/unrealpak-bundle.zip]
* Unpack the **unrealpak-bundle.zip** archive you downloaded anywhere you want.
* Now, drag the folder you created with your mod name onto **Create-Pak.bat**.

![One final drag](https://cdn.discordapp.com/attachments/113148557258657792/632103114962501642/unknown.png)

* A **.pak** file with the same name as your folder will be created. This final **.pak** is your mod.