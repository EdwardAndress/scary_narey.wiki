One of main benefits of using ES6 is being able to split code up into modules. However, most Phaser 3 tutorials covering the basics do most of the work in the Scene class (or functions). It can be a little difficult to find easy-to-follow material on modularising your code, partly because Phaser 3 is relatively new.

# Player Class

Trying to move code for the player into a separate class is an obvious place to start here. This repo, which can be used as boilerplate for setting up a project too, approaches this job by extending the Sprite class:

https://github.com/nkholski/phaser3-es6-webpack

See the Mario.js in the sprites folder. 

This is a straightforward way to start but isn't ideal as it inevitably ends up mixing logic with rendering. This repo, as noted in the dev's comments, also takes a slightly odd approach to the animations (all done in a single, separate file).

When we attempted to re-produce this within our game, the sprite didn't appear. For reasons we didn't quite get to the bottom of, we needed these lines in our extended sprite class, whereas the Mario example didn't:

`this.scene.sys.displayList.add(this);`

`this.scene.sys.updateList.add(this);`

We also generated the animations for the player from within the extended class.

# A better approach

This tutorial (https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-2-dynamic-platformer-3d68e73d494a) demonstrates a way of creating a custom player class which has a sprite as a component. Did it work for us? Did it Hell. With Phaser 3 there are generally many ways of doing the same thing. For example, you can add a sprite to a scene with:

`player = new Phaser.GameObjects.Sprite(scene, x, y, key, frame);`

or...

`player = scene.physics.add.sprite(x, y, key, frame);`

If you use the former, then you have to do things like adding the sprite to the physics subsystem (and display?) explicitly and this isn't brilliantly documented, making tutorials hard to adapt for existing projects. The (perfectly good!) implementation in the tutorial above didn't fit with our design and caused the scene not to render. In short, we'd need to know more about Phaser 3's internals to understand why. 

So we took the simple step of creating a separate player class and simply adding a sprite to it in the constructor using:

`this.sprite = new Phaser.GameObjects.Sprite(...)`

There's more work to be done here as we get a better grasp of the interdependencies between the different components of Phaser. 