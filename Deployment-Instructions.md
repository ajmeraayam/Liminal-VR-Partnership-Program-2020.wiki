- [Single App](#single-app)
- [Launch on Platform](#launch-on-platform)

There are two purposes on deploying the experience into Oculus Quest, one is **running as a single app** for the experience solely inside Quest and **launching the experience into the platform** as one of the categories. To follow these steps, all pre-requisites requirements are needed and there are no existing errors.

## Single App

In order to build the scene into a single app, the Unity must build the selected scene into Android apk.

|   |                                                   Screenshot                                                                               |                                                                  Instruction                                                                                                                                                                                                                                                                                                                                              |
|---|--------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | ![Player setting](Images/Deployment-Player-Setting.png)  ![Identification setting](Images/Deployment-Identification-Setting.png)           | To be able to run it inside Quest, the settings must be based on Oculus Quest naming standard.  To do that:  - Click on Edit -> Project Settings - Open Player tab section - In the Player section, write the player name accordingly and put the version in accord with the build version - In the Identification section, write the Package name as com.liminal.alchemy, the Version* should match with Player section. |
| 2 | ![Scenes in build](Images/Scenes-In-Build.png)                                                                                             | To build APK:  - Click on File -> Build Settings - Within **Scenes in Build section**, include Game.unity. - Within **Android** build section, select Run Device and set it as Default Device - Click on Build  Once the processing is finished, the APK will be built as com.liminal.alchemy                                                                                                                             |

## Launch on Platform

This step can only be done by Liminal VR team, as this is to launch the experience into Liminal Platform, which is only accessible by the company. The experience must be set as .limapp, running as a Unity package.

![Build Limapp](Images/Build-limapp.png)

- Click on Liminal - > Build Window
- Open the Build Tab
- Within the Build tab, select the Target Scene to Game.unity, and select the platform accordingly
- Click Build, Unity will run check on the Liminal Platform
