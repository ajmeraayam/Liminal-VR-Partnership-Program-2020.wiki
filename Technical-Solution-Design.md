- [Introduction](#introduction)
- [Technical Environment](#technical-environment)
- [System Architecture](#system-architecture)
- [Functionalities](#functionalities)
  - [F1 - Generate new recipe](#f1---generate-new-recipe)
  - [F2 - Display recipe](#f2---display-recipe)
  - [F3 - Ingredient and Ladle Animation](#f3---ingredient-and-ladle-animation)
  - [F4 - Responding to recipe actions](#f4---responding-to-recipe-actions)
  - [F5 - Score handling](#f5---score-handling)
  - [F6 - Level handling](#f6---level-handling)
  - [F7 - Recipe completion timer](#f7---recipe-completion-timer)
  - [F8 - Recipe disappear timer](#f8---recipe-disappear-timer)
  - [F9 - Gameplay Instructions](#f9---gameplay-instructions)
- [Implementation Instructions](#implementation-instructions)
- [Non-Functional Specifications](#non-functional-specifications)
- [Summary of Test results](#summary-of-test-results)
- [Known Issues and Risks](#known-issues-and-risks)
- [Other Considerations](#other-considerations)

# Introduction

The project aims to deliver a VR experience intended for ‘pain relief’ category within Liminal Platform. The experience runs within Oculus Quest using Unity engine alongside Oculus platform Sidequest. As the project is mainly developed with Unity (written in C#), the project must utilize SDK provided by Liminal VR. All asynchronous developments are controlled using Git.

The idea is that the experience will deliver a perpetual state of flow where the user may indefinitely get distracted from their chronic pain and discomfort. The experience also provides a chance for ethical research in learning about pain relief despite that the target audience are primarily virtual reality users.

This project is considered ‘advanced’ in the complexity mainly due to the involvement of VR device as well as artistic involvement such as 3D modelling and sound making.

# Technical Environment

The main tools and technologies that were used to complete this project were – Unity game engine, C#, Microsoft Visual Studio/Visual Studio Code, Liminal SDK, Oculus Quest, Sidequest, Liminal Platform, GitHub, FL Studio, Entrow, Jira and MS Teams. The decision to choose Unity over any other game engine, say Unreal, was because the Liminal team had their SDK compatible with Unity and since the application is to be run on Liminal Platform, it should have Liminal’s SDK. Hence, Unity was the only option for the development engine. Unity engine supports C# scripts and so we used C# as our scripting language. Unity also requires Microsoft Visual Studio, and it asks to install Visual Studio during setup, so we went ahead with using Visual Studio and Visual Studio Code as our IDE. 

Our choice as GitHub for source control was not technical based but was familiarity based. Since all of us were more familiar with GitHub and its services, we chose GitHub over Bitbucket or Mercurial or GitKraken. 

We used two different software for background music used in the game. FL studio is much stable and flexible and mainly used for production, as it supports multiple functions such as audio editing, recording, and arranging. It is a very cost-effective software and easier to use for novices. Postproduction of the music, we used Entrow to edit the music since it was familiar to us in terms of all the operations. We wanted music for our game that would loop indefinitely and Entrow is efficient in editing music to loop indefinitely.

# System Architecture

![System Architecture](Images/Overall-System-Architecture.png)

# Functionalities


## F1 - Generate new recipe

![Generate new recipe](Images/GenRecipeFC.png)

## F2 - Display recipe

![Display recipe](Images/DispRecipeFC.png)

## F3 - Ingredient and Ladle Animation

![Ingredient and Ladle Animation](Images/IngredientAnimFC.png)

## F4 - Responding to recipe actions

![Recipe actions](Images/RecipeResponseFC.png)

## F5 - Score handling

![Score handling](Images/ScoreHandlingFC.png)

## F6 - Level handling

![Level handling](Images/LevelHandlingFC.png)

## F7 - Recipe completion timer

![Recipe completion timer](Images/RecipeCompletionFC.png)

## F8 - Recipe disappear timer

![Recipe disappear timer](Images/RecipeDisappearFC.png)

## F9 - Gameplay Instructions

![Gamplay instructions](Images/GameplayInstFC.png)

# Implementation Instructions

Refer to [Development Guide](Development-Guide) 'Getting Started' section for the implementation instruction.

# Non-Functional Specifications

The following section contains all the specifications detail about non-functional requirements, where they are criteria described as ‘important’ within VR experience:

- Visual environment surrounding that is aesthetic and retains consistency. These are the environment theme such as the hut, trees, skybox; and clutter objects such as the baskets and pots. 
- Proper lighting system with for the experience.
- High visibility and visual clarity, especially text and sprites within the board that contains instruction and tutorial.
- Space allocation within the 3D plane that would match the user’s comfort.
- Visual effects that indicate the user’s action as the result, for e.g. when the user completes recipe successfully, a white friendly smoke would appear.
- Soundtracks that complement the game, for e.g. a calm and cheerful background music.
- Smooth animation and transition for each ingredient, interactable object, and instruction board.
- Pacing the flow at the right length to get the best cognitive flow.
- Optimized performance build that that can run on 72 frame per second (based on Oculus Quest standard requirement) and efficient memory space.

# Summary of Test results

|     ID                |     Test Objective                  |     Preconditions                                      |     Steps                                                                                                                    |     Expected result                                                             |
|-----------------------|-------------------------------------|--------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
|     LVPP-107 & 111    |     Integration testing on Unity    |     Have Unity version 2019.1.10f with Liminal SDK     |     Switch the build to Android, set Liminal SDK package, set the project setting, integrate all scenes into one main scene. |     Verify that Emulator can run Liminal Experience                             |
|     LVPP-121          |     Oculus testing                  |     Have Oculus Quest and Sidequest                    |     Build the apk, install apk on Quest, run the apk.                                                                        |     Verify that the experience solely within Quest without performance issue    |

# Known Issues and Risks

One of the main issues is performance, since the experience runs on apk format, meaning that runs on android environment. In this case, running a three-dimensional experience might cause drops in frame rates.

The use of third-party assets within Unity is also extensive. However, rest assured that the selected assets for use are in terms with proper use of license.

# Other Considerations

This project also provides a chance in learning about the reaction from using virtual reality experience. The expression from users provide a general data that would help in future development, particularly healthcare department.