Welcome to this section which presents the steps to install the [Webots simulator](https://cyberbotics.com/) and how to clone the [AROSYS repository](https://github.com/DavidMansolino/AROSYS.git) from Github.

**Previous step:** [Install Virtual Box Software and import image](Install-Virtual-Box-Software-and-import-image)

## 1. Launch the Virtual Machine image
* Double-click on the Virtual Machine image (VMi) in Virtual Box software to start it.
* Close the internet page.
* (Facultative) Change the keyboard entry settings using the icon `DE` on the top right of the Ubuntu desktop.
* Launch `SmartMDSD Toolchain v3.12`.
* Check the box _Use this as the default and do not ask again_, then click on `Launch` button.
* Normally with this VMi you have nothing more to do. Before you should have to import some repository (see ref. [#3](https://wiki.servicerobotik-ulm.de/tutorials:vm-welcome)).
* Close `SmartMDSD Toolchain v3.12`.

## 2. Install Webots software
**Step 1:** Install
* Open internet, go on the [Webots website](https://cyberbotics.com/#download) to download the latest Linux archive version.
* Extract the archive (right-click and `Extract here` or use `tar -xvjf file.tar.b2z`)
* Move the `webots` folder into `/home/smartsoft/SOFTWARE/`
* Delete the archive to save space on the VM.

**Step 2:** Launch
* Open a terminal and go in the `webots` folder: `cd /home/smartsoft/SOFTWARE/webots`
* Launch [Webots](https://cyberbotics.com/) software: `./webots`
* Select your layout configuration between the three possibilities.
* It is possible that you get a warning message about your graphical configuration.
* In menu `Tools`, under `Preferences`, you can change some parameters such as the _OpenGL_ ones for the graphics. Another one useful is the _Startup mode_ under the _General_ tab, to define the behavior of [Webots simulator](https://cyberbotics.com/) when opening a world.
* You can follow the _Webots Guided Tour_ to discover [Webots features](https://cyberbotics.com/#features) through examples.
* You can close the [Webots](https://cyberbotics.com/) software.

## 3. Clone the repository
* Return in the terminal and go in the `repos` folder of Smartsoft: `cd /home/smartsoft/SOFTWARE/smartsoft/repos/`
* Clone the repository: `git clone https://github.com/DavidMansolino/AROSYS.git`

The installation of [Webots](https://cyberbotics.com/) and the copy of the [AROSYS repository](https://github.com/DavidMansolino/AROSYS.git) are complete.

## 4. Verify/configure WEBOTS_HOME
The last configuration to do is to add the path to [Webots](https://cyberbotics.com/) in your profile session.
* Open a terminal.
* Modify the command if you changed the location of [Webots](https://cyberbotics.com/) installation folder otherwise this should be used: `echo -e "export WEBOTS_HOME=/home/smartsoft/SOFTWARE/webots" >> ~/.profile`
* Restart the Virtual Machine image to apply the modification.

**Next step:** [Usage of SmartsoftMDSD Toolchain](Usage-of-SmartsoftMDSD-Toolchain)
