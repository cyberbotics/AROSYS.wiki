# Guideline to create new components for Webots
## For Components
It is important to be consistent with the name used for new components. It should always start with `ComponentWebots` then add a clear name such as `ComponentWebotsRGBCamera`.



## For Systems
If you want to replace the simulator in your system by Webots simulator, please start at XXXX. Otherwise, the following instructions will explain how to create from scratch a system using Webots components to reproduce the `SystemLaserObstacleAvoidP3dxPlayerStageSimulator` which is presented in the following figure.
![Reference system for the tutorial](images/ReferenceSystem.png)

***

**Step 1:** Create a system
This step is carried out just like any other system. 
* Open `SmartMDSD Toolchain v3.12`.
* On the top right, there is an white rectangle with the letter S inside. Click on it and the _Project explorer_ on the left will change.
* Select `File`>`New`>`System Project (Tier 3)`.
* Choose a name for the system respecting the convention. Here type `SystemWebotsLaserObstacleAvoidP3dx` and click on `Next` button.
* Choose to add some _SmartMDSD Model Types_. The default checked box are sufficient for this example, so click on `Next` button.
* Include in the system the components you need. For a simulation using Webots simulator, you need at least `ComponentWebots`. Select also `ComponentWebotsPioneer3DX`, `ComponentWebotsLidar` and `ComponentLaserObstacleAvoid`. Don't worry if you miss a component, you can still add it after.
* Then, click on `Finish` button. The interface will change and open three tabs.

***

**Step 2:** Create the system model

**TargetPlatform**

Start with tab the most on the right. This file is accessible from the _Project explorer_ on the left. Open the _model_ folder and unfold the third file icon called `SystemWebotsLaserObstacleAvoidP3dx.target`. Double-click on the file to edit the `TargetPlatform`. Use the _Palette_ on the right (if not visible, there is a small triangle (pointing on the left) to open it in the top right corner of this window).

* Click on `TargetPlatform` and drag it into the window. One box `PC1` and one box `TargetMiddlewares` inside appears.
* Click on `NetworkInterface` and drag it into the `PC1` box.
* Save the file.


**ComponentArchitecture**

Continue with the middle tab. This file is accessible from the _Project explorer_ on the left. Open the _model_ folder and unfold the second file icon called `SystemWebotsLaserObstacleAvoidP3dx.componentArch`. Double-click on the file to edit the `ComponentArchitecture`. Use the _Palette_ on the right (if not visible, there is a small triangle (pointing on the left) to open it in the top right corner of this window).

* If you miss some components when creating the system, click on `ImportComponents` and drag it into the window. Then, check the components needed and click on `OK` button.
* Click on `ComponentInstance` and drag it into the window. Select all the component that you need for your system. For the example, select all of them and then, arrange their position and shape.
* Click on `Connection` and relies components together with respect to the service used. The results is shown in the next figure.
* Save the file.

![Component architecture result](images/CompArchitecture.png)

**Deployment**

Continue with the last tab. This file is accessible from the _Project explorer_ on the left. Open the _model_ folder and unfold the second file icon called `SystemWebotsLaserObstacleAvoidP3dx.deployment`. Double-click on the file to edit the `Deployment`. Use the _Palette_ on the right (if not visible, there is a small triangle (pointing on the left) to open it in the top right corner of this window).

* Click on `TargetPlatformReference` and drag it into the window. Select `Definition PC1` from the pop-up window and click on `Finish` button.
* Click on `UploadDirectory` and drag it into the `PC1` box.
* Click on `NetworkInterface` and drag it into the `PC1` box. Select `Network Interface eth1` from the pop-up window and click on `Finish` button.
* Click on `ComponentArtefact` and drag it into the window. Select all the component that you include in the model of the previous tab. Arrange them around the `PC1` box.
* Click on `NamingService` and drag it into the window. 
* Click on `Deployment` and relies each component to the `PC1` box. Do the same for the `NamingService`. The results is shown in the next figure.
* Save the file.

![Deployment result](images/Deployment.png)

*** 

**Step 3:** Generate the code and configure Webots parameters

CompWebots
CompRobot
Add system
Fill data folder
world with robot>lidar