# Approach

'Getting Started' tutorials for Phaser 3, including this one (https://phaser.io/tutorials/making-your-first-phaser-3-game/part4) by Phaser 3's author, include code like this for adding a platform to a basic platform game:

platforms = this.physics.add.staticGroup();
platforms.create(400, 568, 'ground').setScale(2).refreshBody();

It's a bit tougher to find good examples of how to extend this approach to the extent of designing a level. It may be that it's not really intended to be. 

The generally-used approach is/seems to be to use a tile map and Phaser's tilemap/tileset classes.

# Creating a Tilemap

This is a great tutorial on the principles: https://medium.com/@michaelwesthadley/modular-game-worlds-in-phaser-3-tilemaps-1-958fc7e6bbd6

It shows how to use an array as a tilemap and includes some basics on a free tool, Tiler. This is what we used for our first prototype. 

Setting a custom property on the tiles in the tileset to indicate which should collide seems to be the easiest way. 

We used some tiles from this site for testing: https://opengameart.org/


