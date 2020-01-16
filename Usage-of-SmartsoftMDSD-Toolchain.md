**Step 2:** Import the components cloned
* Open `SmartMDSD Toolchain v3.10`.
* Click on the tab `Progress` on the bottom right to see what is happening.
* It takes time but wait until the _C/C++ Indexer_ is finished and do nothing during this time.
  * It is possible that the `SmartMDSD Toolchain v3.10` close itself. Launch it again until it finished the _C/C++ Indexer_. 
  * It is also possible that it may turn grey and seem to do nothing. Wait 10 minutes before closing and reopening it.
  * An error message can pop-up saying that it goes out of memory. Choose the option `No` to avoid exiting the software.
  * It may be that the software is really blocked. Close it and reopen it to finish indexing.
* If you encounter some graphical issues, just close and restart the `SmartMDSD Toolchain v3.10`.
* Click on `File`, then `Import`.
* In the new pop-up windows, select `Existing Projects into Workspace` and click on `Next` button.
* In `Select root directory`, click on `Browse`
* Search for the folder `/home/smartsoft/SOFTWARE/smartsoft/repos/ComponentWebotsSimulator` and click on the `OK` button.
* Verify that there is 2 items that will be added and click on the `Finish` button.
* Wait again until the _C/C++ Indexer_ is finished. It should be faster than the first time.


## 6. Verify/configure the paths
* If closed, open `SmartMDSD Toolchain v3.10`.
* On the top right, there is an white rectangle with the letter C inside. Click on it and the _Project explorer_ on the left will change.
* Search for the component called `ComponentSimpleWebotsSimulator` and unfold it.
* Go in `smartsoft/src` and right-click on the file `predeploy.sh`.
* Select `Open With`, then `Other`, search _gedit_, select it and check _Use it for all '*.sh' files_ before choosing `OK` button.
* In _gedit_ windows, search the part where the user is allowed to modify.
* You can modify the world used and the path going to this. It also here where you can add startup option when launching [Webots](https://cyberbotics.com/).
* The last configuration to do is to add the path to [Webots](https://cyberbotics.com/) in your profile session. Open a terminal.
  * Modify the command if you changed the location of [Webots](https://cyberbotics.com/) installation folder otherwise this should be used: `echo -e "export WEBOTS_HOME=/home/smartsoft/SOFTWARE/webots" >> ~/.profile` 
  * Restart the Virtual Machine image to apply the modification.


## 7. Deploy the example

**Step 1:** Generate the code and build the components
* Open `SmartMDSD Toolchain v3.10`.
* On the top right, there is an white rectangle with the letter C inside. Click on it and the _Project explorer_ on the left will change.
* Search for the component called `ComponentSimpleWebotsSimulator` and select it.
* Make a right-click on it and select `Run Code-Generation`.
* Make a right-click on it and select `Build Configurations > Build Selected` and click on `OK` button.
* On the top right, there is an white rectangle with the letter S inside. Click on it and the _Project explorer_ on the left will change.
* Search for the system called `SystemWebotsSimpleLaserObstacleAvoid` and select it.
* Make a right-click on it and select `Run Code-Generation`.
* Make a right-click on it and select `Build Configurations > Build Selected` and click on `OK` button.

**Step 2:** Deploy the system
* Make a right-click on it and select `Deployment Action`.
* [Webots](https://cyberbotics.com/) will open and you should have a window `Deployment` within you have to choose `Yes`.
* On the new popup window (fuschia background), select `menu-start` with the keyboard arrows and validate with `Enter`.
* Switch in the [Webots](https://cyberbotics.com/) windows to see the simulation of a Pioneer avoiding obstacle in a simple environment.
* When you have finished, switch back to the window with fuschia background and select `menu-stop`. It will disappear to close all the other windows. When it appears again, select `quit` and you will be allowed to close the last windows.

## Congratulations!
You just finished the example to use `SmartMDSD Toolchain v3.10` with the [Webots Simulator](https://cyberbotics.com/) simulator. You can now used others worlds with others robots and others controllers. **Remember:** If you change the world used, you will have to make the **Step 1** of [part 7](https://github.com/DavidMansolino/ComponentWebotsSimulator/wiki#7-deploy-the-example) to generate again the files and build the system.
