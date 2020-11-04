- [Project Summary](#project-summary)
- [Setup Client / Developer Machine](#setup-client--developer-machine)
- [Code / Comment Standard](#code--comment-standard)
- [Version Control Policy](#version-control-policy)
- [Deployment](#deployment)
- [Getting Started](#getting-started)
  - [Setup](#setup)
  - [Implementing a Feature](#implementing-a-feature)
- [References](#references)

# Project Summary

Liminal VR is a neuroscience platform to deliver the user a virtual experience, offering from four categories of liminal experience: calm, energy, pain relief, and awe. The objective of this project is to create a VR experience chosen from one of the categories. The experience is developed with Unity game engine, ported into the platform that runs on Oculus Go or Oculus Quest (preferably Quest). The experience must also meet the criteria based on what the platform has to offer, as in accordance with the Psych docs Liminal VR provides. The Psych docs contain technical manual and description, written by a team of psychologist and neuroscientist, that will guide the development to prompt the user into the right emotional and cognition trance.

The desire to expand the idea of virtual reality experience is the reason why this project was offered. The team behind Liminal VR has made multiple partnerships with universities to do research and develop experiences, gathering expansive knowledge across many individuals in the process.

To fulfill this project, the team must develop a virtual reality experience that can be launched within the platform using Liminal SDK. The experience must meet the criteria based on the Psych docs, with the aim of a highly polished experience that is eligible for official publishing.

# Setup Client / Developer Machine

The tools and technology that are needed to run this software are – Unity (Version 2019.1.10f1), C# (.NET SDK), Liminal SDK, Oculus Quest/Go, Sidequest and access to Liminal platform. All the versions of Unity are available at Unity’s download archive [1][1]. If using an IDE like Visual Studio Code, then C# extension can be installed directly through the IDE. Liminal SDK is open for download and can be accessed from [2][2]. The GitHub repository in [2][2] has all the details on how to install the SDK in Unity. Oculus quest is available on its website [3][3]. Sidequest is used to load an APK to Oculus Quest for testing purposes [4][4]. You also need Oculus’ app to test the APK on Oculus Quest. Liminal Platform is accessible for developers and users [5][5].

# Code / Comment Standard

All the code that is related to VR headset and controller should reside in the ControllerScript.cs. All the controller button clicks should be handled by only one script, which is ControllerScript. There are no limits to number of lines for a method, but it is suggested that each sub-functionality of a feature should be separated into methods. Internal variables should be kept private unless those variables should be accessible from the Unity Inspector. Variables that store GameObjects, ParticleSystems or other Script references can be kept public, to access them from the Inspector view in Unity. But direct access of these public variables by other scripts is highly discouraged. The scripts should have some comments that describe the internals of a method or method call. Scripts with no comments are unacceptable.

# Version Control Policy

There should be no direct commits to master branch. All the development work should be done by branching from ‘dev’. Each major feature or patch should have a dedicated branch for that feature. Feature can be integrated to the ‘dev’ branch once it has been tested in Liminal’s emulator (that comes with the SDK) in Unity and on Oculus Quest through Sidequest. A pull request on any branch will require at least 2 approving reviews from other contributors to be able to merge with ‘dev’. Make often commits with smaller chunks of code that create a feature. Single or fewer commits for a major feature is discouraged. Commit messages should summarize the part of the feature that was implemented with this commit.

# Deployment

Refer to [Deployment Instructions](Deployment-Instructions) section

# Getting Started

## Setup

To start the development process, install Liminal SDK in Unity and change the project settings to include the SDK in the project on all the developer machines.

Firstly, change the build settings to Android from the File -> Build Settings -> Android.

![Change Build Settings](Images/Change-Build-Settings.png)

![Remove Vulkan from Graphics API](Images/Remove-Vulkan.png)

![Setting APK name](Images/Set-APK-name.png)

![Change rendering mode to single pass](Images/Single-Pass.png)

Update the Graphics API to remove Vulkan API since it is not used by the Liminal Experience App. Also change the package name to reflect that in the APK. Stereo rendering mode should be changed to Single Pass so the experience can work on Oculus Quest.
 
To build an Experience App that will work on Liminal’s Platform, ensure that Liminal SDK is installed. To ensure if Liminal SDK is installed and visible in Unity, add a line to the manifest.json file that is stored under the Packages folder in the Unity project (line highlighted in figure below).

![Updates to add Liminal SDK to Unity](Images/Manifest-json.png)

![Menu bar for Liminal SDK](Images/Menubar-Unity.png)

When the json file is updated, Unity will automatically download the Liminal SDK Unity package and add the relevant menus to the Unity menu bar. Now to create an Experience App, the Liminal menu (shown in figure above) has an option named Build Window which will setup the Experience App in the currently open scene.

![Setup Experience App](Images/Setup-Exp-App.png)

![Experience App Setup](Images/Post-Exp-Setup.png)

The Experience App will setup VR Avatar that resembles the VR device. This scene file can now be used to build the experience. We repeated the process displayed in the two figures above, every time we wanted to create a new scene to build and test any feature.

## Implementing a Feature

To implement a feature that can work in an Experience App on Liminal Platform, firstly you must create a scene and setup the Experience App as shown in the Setup section. Liminal platform can run one scene, so essentially all the feature of your software/experience/game should be in one scene. Multiple Experience App scenes can be created for individual features but only one scene can be included in the APK to load on the Liminal Platform or Oculus Quest.

After the setup, the scene will look something like what is shown in the figure below. You can add new game objects into the scene by right clicking in the hierarchy section on left.

![Initial scene](Images/Initial-Scene.png)

![Adding a Game Object](Images/Adding-Gameobject.png)

You can get assets from Unity asset store and store them as prefabs in your project as shown in figure below. These prefabs can drag and dropped into the scene that we created. The prefab will show up in the hierarchy as underlined in the second figure below. If you drag and drop the prefab into the hierarchy, it will not become a child of the Experience App. You have to drag the prefab from the hierarchy and place it on the Experience App to make it a child of the App.

![Prefabs](Images/Prefabs.png)

![Adding a floor](Images/Adding-floor.png)

Similarly, you can drag and drop other game objects and prefabs into the scene and make them a child of the Experience App. We will place a hut, some baskets, and some ingredients into the scene in the same way. All the game objects were made into a prefab for future use.

![Setting up hut](Images/Setup-hut.png)

![Game scene with different objects](Images/Different-objects.png)

![Objects in hierarchy](Images/Objs-in-hierarchy.png)

None of these objects have any scripts attached to it right now. So, when we play this scene in Unity, there will be no interactions with the game objects. The objects are only visible in the scene, but nothing will happen when a user clicks them. To make the objects interactable, you must attach scripts to them. To create a new C# script, you can right click in the Project tab and hover to Create and click on C# script (shown in figure below). This will create a new script and you can give it a name. The script will have a skeleton C# class ready with the name of the file as the class name as shown in third figure below. The Start and Update methods are override methods that have their definition in MonoBehaviour class. All the scripts in Unity extend MonoBehaviour when created. But normal C# classes that do not extend MonoBehaviour class can still be used in Unity. These scripts cannot be attached to a game object though. Only the classes that extend MonoBehaviour can be attached to a game object.

![Creating a C# script](Images/Create-script.png)

![New script created](Images/Script-created.png)

![New script](Images/New-script.png)

We will now write 2 scripts to handle the animation of ingredients. The scripts are shown in next 2 figures. These scripts are attached to the game objects in the main scene to execute the animation when user clicks on a basket.

![Parabola Animation](Images/Parabola-Animation.png)

![Animation Handler](Images/Animation-Handler.png)

![Simulate a projectile](Images/Simulate-projectile.png)

You can attach a script to a game object by clicking on the game object and then clicking on Add Component in the Inspector. On clicking Add Component, you can search for the script and click on it to attach it to the game object.

![Add Component to Game Object](Images/Add-Component-to-GO.png)

![Attaching Animation Handler](Images/Attaching-Animation-Handler.png)

After attaching this script, you can run the script in the game. When you press the Play button in Unity, Unity retrieves all the scripts from all the game objects and initializes all the scripts. The Start method will be loaded once, during the start of the scene. The Update method is called every frame by Unity.

![Ingredient animation gif](Images/Ingredient-GIF.gif)


# References

[1]: https://unity3d.com/get-unity/download/archive
[2]: https://github.com/LiminalVR/LiminalSdk-UnityPackage
[3]: https://www.oculus.com/quest/
[4]: https://sidequestvr.com/
[5]: https://liminalvr.com/liminal-platform/

[1]. Unity Technologies, Unity download archive, viewed 12 October 2020, 
<https://unity3d.com/get-unity/download/archive>

[2]. Liminal VR, Liminal SDK Unity Package, viewed 12 October 2020, <https://github.com/LiminalVR/LiminalSdk-UnityPackage>

[3]. Oculus (Facebook Technologies LLC), Oculus Quest, viewed 12 October 2020, <https://www.oculus.com/quest/>

[4]. SideQuest website, viewed 12 October 2020, <https://sidequestvr.com/>

[5]. Liminal VR, Liminal Platform, viewed 12 October 2020, <https://liminalvr.com/liminal-platform/> 
