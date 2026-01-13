# Creating a Music Pack

**Creating a Music Pack manually:**

To create a Music pack, you will need the SCD files you wish to use in the pack and have them properly named according to the Vanilla KH filenames. 
A list of the filenames and the track they associate with can be found here: [TrackList](https://github.com/skylect-dev/SCDToolkit/blob/dev/music_pack_creator/TrackList.txt).


**Prerequisites:**

- One or both template folders.

- One or more SCD files you wish to replace.

- A compression program (7-Zip, WinZip, WinRAR)

- Notepad++ for easier .yml editing


### Important notes:

- Any track you leave out in the pack will be silent in game. (Slot 1 and 2 only).

- If modifying Slot 0 (Vanilla), any unchanged tracks will play the Vanilla track as normal.


**Step 1: Downloading Templates**

- Download one or more of the below template packs and extract it.

[Slot 0](https://github.com/KH-ReFined/KH2-MusicTemplateSLOT0) | [Slot 1](https://github.com/KH-ReFined/KH2-MusicTemplateSLOT1) | [Slot 2](https://github.com/KH-ReFined/KH2-MusicTemplateSLOT2)


**Step 2: Create ‘bgm’ folder within Template**

- Create a new folder within the extracted template named ‘bgm’.


**Step 3: Place SCD files within the ‘bgm’ folder**

- Create or obtain the SCD files you wish to use. Rename them appropriately and place them into the ‘bgm’ folder. (Refer to the TrackList for each Track’s filename).


**Step 4: Edit ‘sys.yml’**

- Open the ‘msg’ folder and then open ‘sys.yml’ with a text editor. This is where you will set the Name and Description for your pack in supported languages. Set the Name and Description of the pack as desired and save the file.


**Step 5: Edit ‘mod.yml’**

- Open the file named ‘mod.yml’ in the root of the Template. In this file you will edit the Title, originalAuthor, and Description as you desire. This is what will be displayed in OpenKH Mod Manager.


**Step 6: ZIP Files**

- Select the items in the template folder and using a program such as WinRAR, WinZip, 7-Zip or another similar program, add the files to a standard ZIP archive.
 
**DO NOT USE WINDOWS “SEND TO > COMPRESSED FOLDER” OPTION IN THE RIGHT CLICK MENU!**
This does not work most of the time and will usually throw an error when installing it into OpenKH.


**Step 7: Profit?**

---

# Using SCDToolkit to create a Music Pack:

 
**Prerequisites:**

- Ensure that you have added any audio files you need to your Library in SCDToolkit.

- Setup any loop points in your SCDs before Pack creation if needed.

### Important notes:

- Other formats will be automatically converted to SCD when making a Pack if it is not already. However, this will not put any loop points in, and so the track will not loop in game.

- For the best results make sure to convert files to SCD *before* creating a Music Pack.


**Step 1: Set up SCDToolkit.**

- Follow this [guide](https://github.com/skylect-dev/SCDToolkit2/blob/main/CreatingSCDFiles.md) for creating SCDs to install and prepare SCDToolkit and create the SCD files needed for the Music Pack.

**Step 2: Building the pack.**

- Click on the Create Music Pack (Kingdom Hearts II - Re:Fined) button. This will open the Music Pack Creator.

- Drag and drop, or use the dropdowns, to assign each Vanilla track a replacement SCD.

- Select the slot(s) which you want to build the pack for and fill out the Music Pack Information fields completely.
    - Note: The Pack Name and Description fields for the in-game info will, by default, use the English name and description for any languages that are not filled.


**Step 3: Exporting and Installing the Pack**

- Click the Export Music Pack button once you have finished.

- Select the location to save the Music Pack archive.

- Once done, run OpenKH Mod Manager and click the Install button (green plus icon).

- Click on Select and install Mod Archive or Lua Script.

- Locate and select the Music Pack archive you just made.

- Make sure the mod is checked in OpenKH, select Mod Loader in the Menu Bar, then Build and Run.

**Step 4: Profit?**