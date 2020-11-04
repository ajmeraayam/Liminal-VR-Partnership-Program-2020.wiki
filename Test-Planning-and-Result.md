- [Introduction](#introduction)
- [Objectives](#objectives)
- [Tasks](#tasks)
- [Test Items](#test-items)
- [Features to be tested](#features-to-be-tested)
- [Features not to be tested](#features-not-to-be-tested)
- [Approach](#approach)
- [Test Cases](#test-cases)
- [Risks and Contingencies](#risks-and-contingencies)
- [Responsibilities](#responsibilities)

# Introduction

Liminal VR is a neuroscience platform to deliver the user a virtual experience, offering from four categories of liminal experience: calm, energy, pain relief, and awe. The objective of this project is to create a VR experience chosen from one of the categories. The experience is developed with Unity game engine, ported into the platform that runs on Oculus Go or Oculus Quest (preferably Quest). The experience must also meet the criteria based on what the platform has to offer, as in accordance with the Psych docs Liminal VR provides. The Psych docs contain technical manual and description, written by a team of psychologist and neuroscientist, that will guide the development to prompt the user into the right emotional and cognition trance.

This document provides the testing planned to ensure the capability of the experience reaches the desired outcome.

# Objectives

- Ensure that users can start the game smoothly
- Ensure the animations are sooth
- Ensure that users will not encounter obstacles during the game
- Ensure that all guides and buttons are clear and easy to find
- Ensure that all logic and code are work without interference or obstacles

# Tasks

- Usability testing
- Lean testing 
- Functional Testing

# Test Items

|     Components to be tested           |     Version Number    |
|---------------------------------------|-----------------------|
|     Start the game                    |     1.0               |
|     Tutorial                          |     1.0               |
|     Ingredient and ladle animation    |     1.0               |
|     Recipe generation                 |     1.0               |
|     Score system                      |     1.0               |
|     Level handling                    |     1.0               |
|     Recipe completion timer           |     1.0               |
|     Recipe disappear timer            |     1.0               |
|     Performance                       |     1.0               |

# Features to be tested

These features are top priorities: 

- Users start the game 
- Teach/ guide the user to play the game
- The selected ingredient will move into the pot to complete the recipe
- Recipe generation
- Keeping the score of the user whilst maintaining the level and difficulty
- Handle the difficulty level for the gameplay
- Recipe completion timer
- Recipe disappear timer
- Performance ensuring that the experience meets the requirement of Oculus Quest policy.

# Features not to be tested

These features are exempted from testing: 

- Unity standard method(s)
- Liminal SDK
- Oculus SDK - if they are included as official framework for the whole project.

# Approach

Software used: Sidequest for Oculus Quest

# Test Cases

| Test Category ID: TC001        |                                                                                                                                  |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Component                      | Start the game                                                                                                                   |
| Purpose                        | User starts the game                                                                                                             |
| Step                           | · Load the experience.  · Choose their type of discomfort.  · The experience fully loads.  · The user clicks on Start button.    |
| Preconditions                  | The User is in VR, has logged into Liminal platform, and chosen ‘Alchemy’ from Pain Relief experience tab.                       |
| Expected Result                | The experience starts, the user is indicated with a bonfire animation and greeted with tutorial.                                 |
| Actual result                  | As the expect result                                                                                                             |
| Priority                       | High                                                                                                                             |
| Estimated Completion Time      | 1 minutes                                                                                                                        |

| Test Category ID: TC002    |                                                                                                                          |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Component                  | Tutorial                                                                                                                 |
| Purpose                    | Teach/ guide the user start the game                                                                                     |
| Step                       | ·Tutorial board loads     · User read the tutorial     · User clicks the button to exit the tutorial     ·Tutorials done |
| Preconditions              | User has started the game                                                                                                |
| Expected Result            | The tutorial can be displayed step by step and can be skipped and exited successfully.                                   |
| Actual result              | As the expect result                                                                                                     |
| Priority                   | High                                                                                                                     |
| Estimated Completion Time  | 2 minutes                                                                                                                |

| Test Category ID: TC003   |                                                                                                                                                                                                                                                                                                                                                                    |
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Ingredient and ladle animation                                                                                                                                                                                                                                                                                                                                     |
| Purpose                   | One of the game mechanics: the selected ingredient will move into the pot to complete the recipe                                                                                                                                                                                                                                                                   |
| Step                      | · User reads the instruction board     · The user clicks on one of the baskets     · The ingredient inside the basket will be animated   into the pot     . The user clicks on the pot     . The ladle above the pot will start a circling motion                                                                                                                  |
| Preconditions             | The user has either finished or skipped the tutorial, and they are following the recipe on the board.                                                                                                                                                                                                                                                              |
| Expected Result           | The ingredient will enter parabolic animation from the basket into the pot. The ladle will enter a circling motion.                                                                                                                                                                                                                                                |
| Actual result             | The controller cast will point into the basket, when clicked, the ingredient will move into the pot before de-spawning. It will spawn again inside the basket. If ladle is clicked, it will enter circling motion as indicated by a screen effect. The system will record the action (inserted ingredient or ladle stirring) as one of the actions for the recipe. |
| Priority                  | High                                                                                                                                                                                                                                                                                                                                                               |
| Estimated Completion Time | 2 minutes                                                                                                                                                                                                                                                                                                                                                          |

| Test Category ID: TC004   |                                                                                                                                         |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Recipe generation                                                                                                                       |
| Purpose                   | Randomly generate recipes when the user starts the game.                                                                                |
| Step                      | · User investigates the instruction board     · The board will generate a recipe     · Procedurally generates new recipe for each level |
| Preconditions             | The user has either finished or skipped the tutorial, and they are following the recipe on the board.                                   |
| Expected Result           | The board procedurally generates new recipes based on the level.                                                                        |
| Actual result             | The board generates recipe using sprites, the visibility of the board is increased.                                                     |
| Priority                  | High                                                                                                                                    |
| Estimated Completion Time | 10 minutes                                                                                                                              |

| Test Category ID: TC005   |                                                                                                                                                                                 |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Score system                                                                                                                                                                    |
| Purpose                   | Keeping the score of the user whilst maintaining the level and difficulty                                                                                                       |
| Step                      | · The user completes the actions for a recipe     · Score will change depending on the recipe completion     · Streak will indicate the difficulty level which the player is in |
| Preconditions             | The player has completed a recipe whether the input is correct or incorrect.                                                                                                    |
| Expected Result           | If the user inputs correct recipe, score and streak will increase, If the user inputs incorrect recipe, score will not increase, and the streak will reset.                     |
| Actual result             | The board correctly handles the scores, and the changes made are in properly displayed on the board.                                                                            |
| Priority                  | High                                                                                                                                                                            |
| Estimated Completion Time | 5 minutes                                                                                                                                                                       |

| Test Category ID: TC006   |                                                                                                                                                                                                                           |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Level handling                                                                                                                                                                                                            |
| Purpose                   | Handle the difficulty level for the gameplay                                                                                                                                                                              |
| Step                      | · The user completes a recipe in chain succession     · The recipe is successful     · The streak reaches a milestone     . Multiple incorrect recipes in a row will also change the level                                |
| Preconditions             | The has completed multiple recipes with the same results and the streak counter reaches a milestone.                                                                                                                      |
| Expected Result           | If the User successfully completed the multiple correct recipes in a row and the counter reaches the level-up, the difficulty will increase. If they unsuccessfully completed in a row, the difficulty still scales down. |
| Actual result             | The level changes as the game flow follows the user’s actions, when they complete four recipes in the first level, the level will increase. The following events are: a screen effect will play and the skybox changes.   |
| Priority                  | High                                                                                                                                                                                                                      |
| Estimated Completion Time | 10 minutes                                                                                                                                                                                                                |

| Test Category ID: TC007   |                                                                                                                                                                                                                                                                                                                   |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Recipe completion timer                                                                                                                                                                                                                                                                                           |
| Purpose                   | One of the game mechanics: once the player reaches level two and beyond, they will be given a time limit to complete a recipe.                                                                                                                                                                                    |
| Step                      | · The player successfully completes four recipes in a row     · The level increases and skybox changes     · The player reaches the next level     . The timer will start counting down     . The timer will also reset for each recipe     . Depending on the difficulty level, the duration of timer will adapt |
| Preconditions             | The player is in the first level and reaching to the next level, the streak counter matches the level-up condition.                                                                                                                                                                                               |
|     Expected Result       | Timer appears on the board as a new game mechanic, it will gradually decrease. When the time runs out, the current recipe will be marked as unsuccessful and the streak counter will reset.                                                                                                                       |
| Actual result             | The timer appears properly, it has two seconds of delay before decreasing. When it reaches zero, the recipe will not be successful, counted as fail and new recipe generates.                                                                                                                                     |
| Priority                  | High                                                                                                                                                                                                                                                                                                              |
| Estimated Completion Time | 15 minutes                                                                                                                                                                                                                                                                                                        |

| Test Category ID: TC008   |                                                                                                                                                                                                                                                                |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Recipe disappear timer                                                                                                                                                                                                                                         |
| Purpose                   | One of the game mechanics: only appears on level three and beyond, serves a challenge where the player must memorize the recipe before it will disappear from the board.                                                                                       |
| Step                      | · The player successfully finishes the level where the first timer appears     · The level increases and skybox changes     · Player reaches the next level     · A second timer appears     · When the timer runs out, the recipe on the board will disappear |
| Preconditions             | The player is in the second level and reaching to the next level, the streak counter matches the level-up condition                                                                                                                                            |
| Expected Result           | The timer will appear as an instruction that the recipe will disappear, when the timer runs out, the recipes will also disappear.                                                                                                                              |
| Actual result             | The timer properly displays the indication, the recipe on board will also disappear without affecting the scores.                                                                                                                                              |
| Priority                  | High                                                                                                                                                                                                                                                           |
| Estimated Completion Time | 15 minutes                                                                                                                                                                                                                                                     |

| Test Category ID: TC009   |                                                                                                                                                                                     |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Component                 | Performance                                                                                                                                                                         |
| Purpose                   | Ensuring that the experience meets the requirement of Oculus Quest policy                                                                                                           |
| Step                      | None                                                                                                                                                                                |
| Preconditions             | None                                                                                                                                                                                |
| Expected Result           | The whole experience runs on 72 frame per second at efficient memory space.                                                                                                         |
| Actual result             | The experience is properly optimized: texture runs on 1024x1024, lighting is baked, and the apk build is less than 60 MBs. It runs on 72 frame per second without existing crashes. |
| Priority                  | High                                                                                                                                                                                |
| Estimated Completion Time | 15 minutes                                                                                                                                                                          |

# Risks and Contingencies

| Risk                                                                                            | Outcome                                                                  | Mitigation                                                                         |
|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Performance: since the experience runs on apk format, meaning that runs on android environment. | Running a three-dimensional experience might cause drops in frame rates. | Remove extra materials.                                                            |
| The third-party assets within Unity.                                                            | License risk.                                                            | Make sure that the selected assets for use are in terms with proper use of license |

# Responsibilities

| Responsibility      | Description                                                                                                                                                                                 | Name                                             |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| Test team           | The people who prepare and execute the test plan and test scripts.                                                                                                                          | Ayam Vipul Ajmera     Ting Lan     Russel Oetomo |
| Team leader         | The person responsible for management of testing resources, preparation, review and execution of test plans and scripts.                                                                    | Ayam Vipul Ajmera                                |
| Technical Architect | The person who reviews test environment specifications in the test plan, sets up and maintains the test environment and manages the quality assurance process for the installation program. | Russel Oetomo                                    |
| Content Manger      | The person who is responsible for resolution of any content faults identified during the test process.                                                                                      | Ting Lan                                         |
| Sponsor             | The person who helps the team have a better communicate with product owners and advise in the process of teamwork.                                                                          | Amir Homayoon Ashrafzadeh                        |
| Product Owner       | The person who the team ultimately reports to and who can clarify product requirements.                                                                                                     | Damian Moratti                                   |
