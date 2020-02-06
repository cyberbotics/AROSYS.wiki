Welcome to this section which presents the steps to import components/system in the [SmartsoftMDSD Toolchain](https://wiki.servicerobotik-ulm.de/smartmdsd-toolchain:start) software and how to deploy a system.

**Previous step:** [Install Webots and clone repository](https://github.com/DavidMansolino/AROSYS/wiki/Install-Webots-and-clone-repository)

## 1. Import the components and system cloned
* Open `SmartMDSD Toolchain v3.12`.
* Click on the tab `Progress` on the bottom right to see what is happening.
* It takes time but wait until the _C/C++ Indexer_ is finished and do nothing during this time.
  * It is possible that the `SmartMDSD Toolchain v3.12` close itself. Launch it again until it finished the _C/C++ Indexer_.
  * It is also possible that it may turn grey and seem to do nothing. Wait 10 minutes before closing and reopening it.
  * An error message can pop-up saying that it goes out of memory. Choose the option `No` to avoid exiting the software.
  * It may be that the software is really blocked. Close it and reopen it to finish indexing.
* If you encounter some graphical issues, just close and restart the `SmartMDSD Toolchain v3.12`.
* Click on `File`, then `Import`.
* In the new pop-up windows, select `Existing Projects into Workspace` and click on `Next` button.
* In `Select root directory`, click on `Browse`
* Search for the folder `/home/smartsoft/SOFTWARE/smartsoft/repos/AROSYS` and click on the `OK` button.
* Verify that all the items will be added and click on the `Finish` button.
* Wait again until the _C/C++ Indexer_ is finished. It should be faster than the first time.

## 2. Verify/configure WEBOTS_HOME
The last configuration to do is to add the path to [Webots](https://cyberbotics.com/) in your profile session.
* Open a terminal.
* Modify the command if you changed the location of [Webots](https://cyberbotics.com/) installation folder otherwise this should be used: `echo -e "export WEBOTS_HOME=/home/smartsoft/SOFTWARE/webots" >> ~/.profile`
* Restart the Virtual Machine image to apply the modification.

## 3. Deploy the system
**Step 1:** Generate the code and build the components
* Open `SmartMDSD Toolchain v3.12`.
* On the top right, there is an white rectangle with the letter C inside. Click on it and the _Project explorer_ on the left will change.
* For all Webots components imported, please do the following instructions:
  * Search for the component and select it.
  * Make a right-click on it and select `Run Code-Generation`.
  * Make a right-click on it and select `Build Configurations > Build Selected` and click on `OK` button.
* On the top right, there is an white rectangle with the letter S inside. Click on it and the _Project explorer_ on the left will change.
* Search for the system that you want to deploy and select it.
  * Make a right-click on it and select `Run Code-Generation`.
  * Make a right-click on it and select `Build Configurations > Build Selected` and click on `OK` button.

**Step 2:** Deploy the system
* Make a right-click system that you want to deploy and select `Deployment Action`.
* A new popup window called `Deployment` will appear within you have to choose `Yes`.
* On the new popup window (fuschia background) called `Global Scenario Control`, select `menu-start` with the keyboard arrows and validate with `Enter`.
* [Webots](https://cyberbotics.com/) will open and the simulation of the system will start.
* When you have finished, switch back to the window with fuschia background and select `menu-stop`. It will disappear to close all the other windows. When it appears again, select `quit` and you will be allowed to close the last windows. If another console window is still open, close it as well.

## Congratulations!
You just finished the tutorial to use `SmartMDSD Toolchain v3.12` with the [Webots Simulator](https://cyberbotics.com/) simulator. You can now used others worlds with others robots and others controllers.

For tutorial on how to use [Webots](https://cyberbotics.com/) components, please refer to the [Guideline : how to use Webots components](https://github.com/DavidMansolino/AROSYS/wiki/Guideline-:-How-to-use-Webots-components-%3F).

For tutorial on how to create [Webots](https://cyberbotics.com/) components, please refer to the [Guideline : how to create Webots components](https://github.com/DavidMansolino/AROSYS/wiki/Guideline-:-how-to-create-Webots-components-%3F).

For tutorials on how to create SmartMDSD component, system and more, please refer to the [technical Wiki](https://wiki.servicerobotik-ulm.de/tutorials:start) of [Service Robotics](http://www.servicerobotik-ulm.de/wpr/) from [Ulm University of Applied Sciences](https://studium.hs-ulm.de/en/Pages/Incomings.aspx).
