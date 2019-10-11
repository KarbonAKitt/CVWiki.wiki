# Tools and Downloads
There are quite a few programs that can be used to create mods for Code Vein, here are the ones that will be used throughout this guide.

## For Just About Everything:
* Umodel Viewer: https://www.gildor.org/en/projects/umodel
* Unreal Engine 4.18.3: https://www.unrealengine.com/download
* UnrealPak: //(Comes with UE4)
    * UnrealPak Script: //TODO: Upload the .pak scripts
* QuickBMS: https://aluigi.altervista.org/quickbms.htm
    * QuickBMS .pak Script: https://aluigi.altervista.org/bms/unreal_tournament_4.bms
* u4pak: https://github.com/panzi/u4pak
    * python: https://github.com/panzi/u4pak
## For 3D Editing:
* Blender (Free): https://www.blender.org/download/
    * Blender PSK Plugin: https://github.com/Befzz/blender3d_import_psk_psa
* 3DS Max (Paid): https://www.autodesk.com/products/3ds-max/
    * 3DS Max PSK Plugin: https://www.gildor.org/projects/unactorx

## For Texture Editing
* GIMP (Free): https://www.gimp.org/downloads/
* PhotoShop (Paid): https://www.adobe.com/products/photoshop

## For Audio Editing
* wwiseutil: https://github.com/hpxro7/wwiseutil/releases
* Foobar2000: https://www.foobar2000.org/download
    * vgmstream Plugin: https://github.com/losnoco/vgmstream/releases
* Wwise: https://www.audiokinetic.com/download/
* Wwise *.BNK File Extractor: https://github.com/eXpl0it3r/bnkextr/releases

# Extracting Game Files
To get assets for editing and finding references, you will need to extract Code Vein's pak files. While you can extract a single file at a time, it is recommended to extract all files to a separate folder for convenience.

Note the files generated with the following method will not be directly editable. The files will be in .uasset, .ubulk, and .uexp format, which will need to be converted into their proper file types if they can be for further use.

Below are two methods to extract the .pak files

### The unrealpak.exe Extract-All Method 
* Download **unrealpak-bundle.zip** with the bundled extract and pack script here.
* Unpack the archive you downloaded anywhere you want.
* Select and drag any of the **.pak** files from Code Vein's install directory onto Extract-Pak.bat
* The extracted files will be placed into the same folder, this may take several seconds to minutes to finish.

### The umodel Individual-Extract Method 
* If you wish to extract a single uasset or folder file at a time, **umodel** can be used to export them.
* Download umodel here and launch it from **umodel.exe**
* Change the _**Path to game files**_ to your Code Vein installation folder, usually `C:\Program Files (x86)\Steam\steamapps\common\CODE VEIN`.
* Locate the folder or asset you want to extract from within umodel's GUI.
* For single assets, **right click** the item in umodel and select _**Save packages**_ from the drop-down menu.
* For whole folders, **right click** the folder in umodel and select _**Save folder**_ packages from the drop-down menu.

# Setting Up Unreal Engine
* With the Epic Games Launcher installed, navigate to the _**Unreal Engine**_ tab, and then the _**Library**_ sub-tab.

![Tabs](https://cdn.discordapp.com/attachments/113148557258657792/632034733399736320/Screenshot_1.png)

* Here you will install **Unreal Engine Version 4.18.3** by clicking the _**+**_ icon next to _**ENGINE VERSIONS**_. This will default to the latest version of Unreal Engine.

![+](https://cdn.discordapp.com/attachments/113148557258657792/632036720119906346/unknown.png)

* Change the version to **4.18.3** by clicking the small arrow next to the current version, and finding _**4.18.3**_ in the drop-down list.

![version](https://cdn.discordapp.com/attachments/113148557258657792/632037403842052126/unknown.png)

* With the proper version selected, click the install button to install **Unreal Engine Version 4.18.3.** 

![install](https://cdn.discordapp.com/attachments/113148557258657792/632037934715109395/unknown.png)

* Select your installation folder, somewhere with at least **10GB** of free space, and wait for the installation to complete before proceeding.

# Creating a Mod Project in Unreal Engine 4
Example projects will be provided in this repository, but if you would like to create your own, you can follow these steps.

* To create a project, you first need to launch **Unreal Engine 4.18.3** from the **Epic Games Launcher.** This will start loading **Unreal Editor** and bring up a _New Project_ prompt.

* The project name and folder location can be anything you want, what is important here is that you choose to make a _**Blank**_ project with _**No Starter Content**_ before pressing _**Create Project**_ to continue.

![project settings](https://cdn.discordapp.com/attachments/113148557258657792/632049738740662272/unknown.png)

* The editor will now load your new empty project, from here you can start importing and organizing the assets your mod will use.