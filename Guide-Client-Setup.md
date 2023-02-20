There are not too many differencies between a normal client and one used for development. One thing to remember is to not use any client mods (unless you REALLY know what you are doing), as they may lead to inaccurate results when working on a project. Mainly there are a few file "tweaks" and some extra commands you can use.


**Important Note**

If you use windows notepad to open/edit these files, make sure that you save it correctly as a .cfg file. Notepad can quietly change the suffix to .txt if you have the "hide file extenstions for known file types" box checked in the folder options menu in windows explorer causing them not to work correctly.


***

Make sure your file: swgemu.cfg contains the following:

* .include "swgemu_login.cfg"
* .include "swgemu_live.cfg"
* .include "swgemu_preload.cfg"
* .include "options.cfg"
* .include "user.cfg"


Add the following to the client's user.cfg file.


`[SWGClient]
allowMultipleInstances=true`

This allows multiple instances on one computer.


`[ClientUserInterface]
debugExamine=1`

This allows you to get debug information like x,y,z, cellid, .iff info etc when you /examine an object in-game.


`[ClientGame]
0fd345d9 = true`

This enables access to in-game admin commands (if you have the appropriate admin level set on your account).


***


For detailed world information in-game press:

Shift+Control+G

This brings up an information box on-screen with all the info you could need for placing spawns or items including X, Y, Z coords, object rotation and CellID etc.

***


Two other useful commands for obtaining world or object information are:


/dumpTargetInformation (/dumpT)

/dumpZoneInformation (/dumpZ)


Both print to your screen and you also receive an email with the same information. Very useful when placing objects or buildings etc

***

swgemu_live.cfg will need the following for the tre files.

'[SharedFile]
	maxSearchPriority=22
	searchTree_00_21=mtg_patch_022.tre
	searchTree_00_20=mtg_planets.tre
	searchTree_00_19=mtg_patch_021.tre
	searchTree_00_18=mtg_patch_019.tre
	searchTree_00_17=mtg_patch_018.tre
	searchTree_00_16=mtg_patch_017.tre
	searchTree_00_15=mtg_patch_016.tre
	searchTree_00_14=mtg_patch_015.tre
	searchTree_00_13=mtg_patch_014.tre
	searchTree_00_12=mtg_patch_013_configurable_02.tre
	searchTree_00_11=mtg_patch_012_configurable_01.tre
	searchTree_00_10=mtg_patch_011_files_01.tre
	searchTree_00_9=mtg_patch_010_object_01.tre
	searchTree_00_8=mtg_patch_009_Shader_01.tre
	searchTree_00_7=mtg_patch_008_texture_04.tre
	searchTree_00_6=mtg_patch_007_texture_03.tre
	searchTree_00_5=mtg_patch_006_texture_02.tre
	searchTree_00_4=mtg_patch_005_texture_01.tre
	searchTree_00_3=mtg_patch_004_appearance_04.tre
	searchTree_00_2=mtg_patch_003_appearance_03.tre
	searchTree_00_1=mtg_patch_002_appearance_02.tre
	searchTree_00_0=mtg_patch_001_appearance_01.tre'
