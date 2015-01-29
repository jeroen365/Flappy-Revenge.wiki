Welcome to the Flappy-Revenge wiki!
# Proposal
## Flappy Revenge
The app I’ll be making will be the sequal to Flappy Bird. Flappy has spent countless hours pointlessly flying past, and dying to, tubes and has frustrated thousands of people around the world. And he’s back for revenge. In Flappy Revenge Flappy will have the opportunity to upgrade himself to get rid of those pesky tubes and release the frustration players have build up over the past  year. Upgrades include but not limit to : Extra lives, wall hacks and (nuclear) weapons.


## Features of MVP
* A fully functional Flappy Bird game.
* Collectable points per gameplay.
* Collectable points overal used for upgrades.
* A list of various upgrades you can purchase
* An upgrade store. 
* Leaderbords (?)

## Sketches

The main routine of the game will look like this ![views](https://github.com/jeroen365/Flappy-Revenge/blob/master/naamloze%20map/Views.jpg)

This means the players has two options to chose from when he starts/dies. He either continues playing or he presses shop and buys items with his new earned coins.

## MVP

The minimal viable product will be a fully functional flappy bird game. Fully functioning includes a point system, a restart menu and at least one upgrade buyable in the game's shop.

## Parts of the game

As can be seen in the sketches the game will have 3 possible screens but only 2 views. First the player will be presented with the menu stating 'start' or 'menu'. Next the gameplay scene will be presented in which the player can tap to control the bird and dodge the pipes. Every time the bird traverses a pipe gap he will be rewarded with a point, accompanied by a 'pling'  sound so the player knows he got a point. As the player gets more points per gameplay the game will get harder by producing more pipes. Every run the amount of points the player gets will be added to the total amount of points the player has over each of its games. These global points will be used in the upgrade store.

When the player clicks 'Shop' he will be presented with the second view in which he can chose to buy upgrades with the points he collected. These upgrades will initially be to make the bird survive longer, such as an extra life, might include some aesthetics such as the christmas hat shown on the screenshot and later will be to make the bird feel powerful such as lasers, which will be fire-able by pressing a fire button somewhere on the screen.

## API's

Flappy Revenge will be build using SpriteKit and standard Xcode API's. Points and potential upgrades will be saved in NSUserdefaults.

## Potential struggles

A potential problem would be to switch from a SpriteKit gamescene to a new view. This could be overcome by just presenting a label in which the store will be shown instead of a new view. 

Other struggles might be to implement increasing difficulty to prevent Flappy from cruising through the level when he has a particular upgrade. In other words to prevent Flappy from becoming OP.

## Similar Applications

Of course the main application this will resemble will be Flappy Bird. The visual style will be very similar but the gameplay will differ after the first few runs ( when the player will be able to upgrade Flappy).  The upgrade system will work similar to many other games, for instance Paper Flight where the user can buy upgrades to his paper plane to fly even further.