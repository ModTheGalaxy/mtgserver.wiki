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





 but the server has not been built.

Also the 





We just need to do a couple of things before we can load the server code.

First in the terminal window that opened, type:

`sudo apt-get update` and enter.

This will update the package lists for new and existing programs. Google it if you want to know more, but its good to get any new security updates etc. When updated, your now going to upgrade to the latest versions. So type.

`sudo apt-get upgrade` and enter.

You will now see the upgrade process start. Accept where necessary let it finish. It sould only take a short while.

[[images/devenv_setup/0009_apt_upgrade.png]]

Ok, thats the housekeeping done, now we can move on to actually installing the server code and the dependancies.

In a web browser, navigate to https://github.com/ModTheGalaxy/DevEnv

I've taken Scurby and Lordkators scripts and edited them for the MtGServer. Full instructions are on the front page, but we'll continue here.

About halfway down the read me is a long chain of commands. Highlight and copy this and then paste it into your teminal window.

[[images/devenv_setup/0010_devenv_command.png]]

It may start automatically, thats fine if it does. It will download a few packages and clone the DevEnv repo into the VM. When finished type cd ~/DevEnv/bin and enter.

Now type ./reqd and enter.

[[images/devenv_setup/0011_devenv_bin.png]]

Again answer Y and accept where necessary, the installation of the required dependancy packages will start and you can just let it do it's thing.

When finished type ./setup and enter.

[[images/devenv_setup/0012_devenv_setup.png]]

It will now start to clone the MtGServer repo to the VM.

When the clone has finished, it will ask you for a password for the SQL database, enter 123456

[[images/devenv_setup/0013_devenv_sql.png]]

You may be asked for the sudo password first (depending on how much time has elapsed since the start), which is also 123456, so you'll either enter it two or three times.

When setup, you should now get the message to build the server.

[[images/devenv_setup/0014_devenv_build.png]]

Accept and you will see the build process start. It will appear to freeze as it clones the publicEngine repo, this if fine as there is no progress counter and should take a couple of minutes or so.

[[images/devenv_setup/0015_devenv_engine.png]]

The build process will continue after the engine clone and should take about 30-60 mins depending on the speed of you computer.

Now would be a good time to copy the tre files into the VM. I have set up a shared folder to use if you wish, or you can do it however you like.

If you make a folder on your C drive and call it vmshare you can copy your tre files into here. To access it from the VM, open a new terminal and type "sudo mount -t vboxsf vmshare ~/share/" and enter.

[[images/devenv_setup/0017_devenv_vmshare.png]]

[[images/devenv_setup/0018_devenv_vmshare2.png]]

In the VM file explorer, you will see a new folder at the bottom of the list /share. Click and you can drag your tre files to the /workspace/tre folder. If you do this before the server has finished building, it will automatically start the server one the build has finished.

[[images/devenv_setup/0019_devenv_tre.png]]

One the server has started, let it build all the navmeshes, then save and stop the server.either type shutdown in the console, ctrl-C. shutdown is the safer method of the two.

Now one final thing before the server is ready for use. Setup MySQL.


**MySQL Setup**


To set up MySQL Workbench, open a new terminal window and use the following commands.

`sudo mysql -u root`

`use mysql;`

`update user set password=PASSWORD("12345678") where User='root';`

`UPDATE user SET plugin='mysql_native_password' WHERE User='root';`

`FLUSH PRIVILEGES;`

`exit;`

[[images/devenv_setup/0020_workbench1.png]]

You can now click the workbench icon on the VM desktop.

Click the Local Instance 3306 box on the left and enter 12345678 for the password.

[[images/devenv_setup/0021_workbench2.png]]

Click continue anyway and the app will open. Expand the swgemu tab on the bottom left hand side.

Highlight the galaxy tab, hover the mouse over it and click the table icon. you will see the default settings for the server. You'll need to change this for your ip address and the server name if you wish to.

[[images/devenv_setup/0022_workbench3.png]]

Change the IP to the IP in the right hand conky window, mine was 192.168.1.226 yours may be different.

[[images/devenv_setup/0023_workbench4.png]]

[[images/devenv_setup/0024_workbench5.png]]

[[images/devenv_setup/0025_conky.png]]

To edit the admin level of an account, select the accout table icon in the schema window.

[[images/devenv_setup/0026_sql_acc1.png]]

Now in the row for your account, change the number in the admin_level column to 15.

[[images/devenv_setup/0027_sql_acc2.png]]

Click apply, apply and close. Reboot VM.

In the terminal that opens, type ./core3 and enter.

Congratulations, you should now have a working MtGServer.


If you prefer using the console, a command line version for setting up MySQL can be found [here.](https://github.com/ModTheGalaxy/mtgserver/wiki/Guide-MySQL-Setup---Command-Line)

