# Guideline to create new components for Webots
## For Components
It is important to be consistent with the name used for new components. It should always start with `ComponentWebots` then add a clear name such as `ComponentWebotsRGBCamera`.



## For Systems
If you want to replace the simulator in your system by Webots simulator, please start at XXXX. Otherwise, the following instructions will explain how to create from scratch a system using Webots components to reproduce the `SystemLaserObstacleAvoidP3dxPlayerStageSimulator`.

**Step 1:** Create a system
This step is carried out just like any other system. 
* Open `SmartMDSD Toolchain v3.12`.
* On the top right, there is an white rectangle with the letter S inside. Click on it and the _Project explorer_ on the left will change.
* Select `File`>`New`>`System Project (Tier 3)`.
* Choose a name for the system respecting the convention. Here type `SystemWebotsLaserObstacleAvoidP3dx` and click on `Next` button.
* Choose to add some _SmartMDSD Model Types_. The default checked box are sufficient for this example, so click on `Next` button.
* Include in the system the components you need. For a simulation using Webots simulator, you need at least `ComponentWebots`. Select also `ComponentWebotsPioneer3DX`, `ComponentWebotsLidar` and `ComponentLaserObstacleAvoid`. Don't worry if you miss a component, you can still add it after.
* Then, click on `Finish` button. The interface will change and open three tabs.

**Step 2:** Create the system model
* TargetPlatform
  * Texte
  * Texte
  * Texte
  * Texte
  * Texte
* Deployment
* ComponentArchitecture

CompWebots
CompRobot
Add system
Fill data folder
world with robot>lidar