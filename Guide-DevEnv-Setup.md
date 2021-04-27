**Development Environment Setup**

Requirements.

    VirtualBox
    MtGServer VM download
    Folder on C drive called /vmshare

Before you start anything, create a folder on your host machine, /vmshare

copy the tre files to this folder, we can copy them to the VM soon.

Open virtualBox and select "import appliance" from the file menu.

[[images/devenv_setup/0001_import.png]]

Navigate to where you saved the MtGServer download and select the file. Click next and select "Include all network adapter MAC addresses". It's good to get into the habit of selecting this as it save having to keep changing the IP address in your client if you add a new VM. For this VM you must do it as the IP address is set for bot IP and the MySQL database. Click Import.

[[images/devenv_setup/mtg_002.PNG]]


When the import has finished, the VM will be shown in the left hand pane. Right click on the Vm and select settings. Adjust the settings for your computer. Memory allocation, cores etc. Just make sure the invalid settings icon is not displayed at the bottom of the box, if it is, fix any problems and continue. When finished, click OK. You can double click the VM to start it.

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

The server will pull the latest code from the repository, then build the changes.

That's it, job done.... Almost.

We now just have to copy the tre files to the server.

There is a shared folder set up between the VM and the host system.

You will need to make a folder on the C drive of your host called c:\vmshare

[[images/devenv_setup/mtg_003.png]]

If you copy your tre files to this folder, it's easy just to select them and copy them across.

Of course if you know other methods, your free to do it however you want. The tre files just need to be in..

/home/swgemu/workspace/tre

Once the tre files are copied across, if you did this in the order of the guide. Once the server has built, it will then just run from the build script.

The SQL database, is already setup and there is a config-local.lua in /MMOCoreORB/bin/conf

This should mean, you really haven't anything else to do.

Wait for the build to finish, then run. Afterthat, you should be able to connect from your network to the server.

IP address is 192.168.1.233 if nothing has been changed. 

This is the IP address you need to plug into your swgemu_login.cfg in your client.

You should now be able to connect from your local network.

Connecting from an external IP address is possible, but beyond the scope of this guide.

Enjoy :)