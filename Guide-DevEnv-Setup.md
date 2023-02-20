**Development Environment Setup**

This VM is now based on Linux Mint 20.1 and replaced the old Debian 8 VM. All repo code is included (but not built to save download space), and the IP and SQL database are set up and ready to go. It comes with VS Code, Chrome and discord pre installed.

All that needs to be done is install the virtualBox and the VM and copy over the tre files.

There is one script to run that will pull the latest code from the MtGServer repo, build and then run the server in one go.

There is also a bash script located on the desktop called update-vm.sh. This will update the latest operating system and software updates. It's advisable to run this every so often by opening a terminal at the desktop and running:

`./update-vm.sh`

You will be asked for the sudo password - 123456, then it will fetch and install the updates and reboot.

Requirements.

    VirtualBox
    MtGServer VM download
    Folder on C drive called /vmshare
    MtG Tre files.

The VM download is [here.](https://drive.google.com/file/d/1Nk3_RwS31HgJoCeF0N4ZjLa_iVu7YKez/view?usp=sharing)

The tre files are located [here.](https://mega.nz/folder/fw0EzZ4I#RfRwyqE859Ad3kGlQv7T4Q)

### Sudo password: 123456

Before you start anything, create a folder on your host machine, C:\vmshare

Copy the tre files to this folder, we can copy them to the VM soon.

Open virtualBox and select "import appliance" from the file menu.

[[images/devenv_setup/0001_import.png]]

Navigate to where you saved the MtGServer download and select the file. Click next and select "Include all network adapter MAC addresses". It's good to get into the habit of selecting this as it save having to keep changing the IP address in your client if you add a new VM. For this VM you must do it as the IP address is set for both IP and the MySQL database. Click Import.

### If you forget to include MAC addresses or have an IP conflict:
### Guide for changing IP address in DB [here.](https://github.com/ModTheGalaxy/mtgserver/wiki/Guide-MySQL-Setup---Command-Line)

[[images/devenv_setup/mtg_002.PNG]]


When the import has finished, the VM will be shown in the left hand pane. Right click on the VM and select settings. Adjust the settings for your computer. Memory allocation, cores etc. Just make sure the invalid settings icon is not displayed at the bottom of the box, if it is, fix any problems and continue. When finished, click OK. You can double click the VM to start it.

You should then see the VM desktop.

[[images/devenv_setup/mtg_004.PNG]]

With this VM, the MtGServer code is already downloaded and the MySQL database is already set up for access on your local network.

All you need to do now is update the code, copy the tre files to the VM and build the server.

Sounds a lot, but, most of the hard work has been done already.

Let's deal with the update and build process first.

Open the file explorer and navigate to ~/swgemu/workspace/mtgserver

[[images/devenv_setup/mtg_005.png]]

Right click in the right hand pane, somewhere under the files. Select open in terminal from the drop down.

A terminal will open in that folder.

type ./update.sh and press enter.

[[images/devenv_setup/mtg_006.png]]

The server will pull the latest code from the repository, then build the changes. Once it finishes building, it will start the server for you.

That's it, job done.... Almost.

We now just have to copy the tre files to the server. Now would be a good time while the server is building so the server will start correctly after the build.

There is a shared folder set up between the VM and the host system.

You will need to make a folder on the C drive of your host called C:\vmshare

[[images/devenv_setup/mtg_003.png]]

If you copy your tre files to this folder, it's easy just to select them and copy them across.

Of course if you know other methods, your free to do it however you want. The tre files just need to be in..

/home/swgemu/workspace/tre

Once the tre files are copied across, you can just wait for the build script to finish.

The SQL database, is already setup and there is a config-local.lua in /MMOCoreORB/bin/conf

This should mean, you really haven't anything else to do.

Wait for the build to finish and the server to start. You should be able to connect from your network to the server.

IP address is 192.168.1.233 if nothing has been changed. 

This is the IP address you need to plug into your swgemu_login.cfg in your client.

You should now be able to connect from your local network.

Connecting from an external IP address is possible, but beyond the scope of this guide.

## [Guide to edit SQL DB.](https://github.com/ModTheGalaxy/mtgserver/wiki/Guide-MySQL-Setup---Command-Line)

Enjoy :)