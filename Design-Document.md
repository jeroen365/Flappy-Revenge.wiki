Welcome to the Flappy-Revenge wiki!
# Proposal
## Flappy Revenge
The app I’ll be making will be the sequal to Flappy Bird. Flappy has spent countless hours pointlessly flying past, and dying to, tubes and has frustrated thousands of people around the world. And he’s back for revenge. In Flappy Revenge Flappy will have the opportunity to upgrade himself to get rid of those pesky tubes and release the frustration players have build up over the past  year. Upgrades include but not limit to : Lasers, easy game mode and skins.


## Features of the game
* A fully functional arcade game.
* Highscores.
* Collectable points overal used for upgrades.
* A list of various upgrades you can purchase
* An upgrade store. 


## Sketches

The main routine of the game will look like this ![views](https://github.com/jeroen365/Flappy-Revenge/blob/master/Doc/Views.jpg)

This means the players has two options to chose from when he starts/dies. He either continues playing or he presses shop and buys items with his new earned coins.

## MVP

The minimal viable product will be a fully functional flappy bird game. Fully functioning includes a point system, a restart menu and at least one upgrade buyable in the game's shop.

## Parts of the game

As can be seen in the sketches the game will have 3 possible screens but only 2 SKScenes. First the player will be presented with the GameScene. As soon as the player touches the screen the game starts. In The gameplay scene will  the player can tap to control the bird and dodge the pipes. Every time the bird traverses a pipe gap he will be rewarded with a point, accompanied by a 'pling'  sound so the player knows he got a point. Every run the amount of points the player gets will be added to the total amount of points the player has over each of its games. These global points will be used in the upgrade store.

When the player clicks 'Shop' he will be presented with the second SKScene in which he can chose to buy upgrades with the points he collected. These upgrades will initially be to make the bird survive longer, such as an easy game mode, might include some aesthetics such as the christmas hat shown on the screenshot and later will be to make the bird feel powerful such as lasers, which will be fire-able by pressing a fire button somewhere on the screen. Items bought will be added to the NSUserdefault Inventory. 

When the ShopScene reveals the GameScene, NSUserdefaults will be loaded to check for bought upgrades. GameScene will adept according to these upgrades, for instance by adding a fire button or widening the pipe gaps when easy mode is bought.

## Classes

Different classes will load the textures and attributes for SKSpriteNodes used in the game. All nodes will be positioned in the GameScene, because they need the frame of GameScene to position them self in proportion to each other. Due to the programmatically positioning of the Nodes nearly every Node needs the position of the frame of GameScene or the position of another Node, hence GameScene is a pretty long class. When the bird hits a pipe, the ground of the frame borders, the gameOverMenu will be presented. This is a node containing various labels, initialized in gameOverMenuItems. GameScene will recognize touches according to the label their names, and act accordingly. 

ShopScene presents the game shop and handles user interaction. It saves all bought items in the Inventory NSUserdefault. SchopScene loads a background and a node named ShopItems, containing all items. ShopItems is a node with a fixed sized which initializes every shop item with the class ShopItem. 

## API's

Flappy Revenge will be build using SpriteKit and standard Xcode API's. Points and upgrades will be saved in NSUserdefaults.

## Similar Applications

Of course the main application this will resemble will be Flappy Bird. The visual style will be very similar but the gameplay will differ after the first few runs ( when the player will be able to upgrade Flappy).  The upgrade system will work similar to many other games, for instance Paper Flight where the user can buy upgrades to his paper plane to fly even further.