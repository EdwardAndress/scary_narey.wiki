# The Weapon Plugin

Phaser 3 doesn't have a built-in plugin for including weapons. The author has ported the built-in plugin from Phaser 2 to Phaser 3, but it has to be separately loaded into the game. It can be found here:

https://github.com/16patsle/phaser3-weapon-plugin

It includes instructions for loading the plugin into a game but these are based, it seems, on an approach which doesn't use Webpack. When using Webpack the objective is that all code is transpiled into a single, redistributable bundle rather than some code being imported/loaded at runtime and therefore having to be distributed as a separate file. It's also possible to include other data, such as images, in a Webpack bundle and we might look at this as the project develops. For the time being the objective is just to make sure that all code is bundled.

This approach therefore isn't suitable (taken from the plugin's readme):

`function preload ()`
`{`
    `this.load.scenePlugin('WeaponPlugin', 'path/to/WeaponPlugin.js', 'weaponPlugin', 'weapons');`
`}`

# Including with Webpack

There don't appear to be any straightforward tutorials on this and a post on the Phaser 3 forum didn't receive any replies. However, the Phaser 3 Discord channel was a great source of help and this solution relies on some advice found there.

The first step, having installed the plugin using yarn or npm (see the readme) is to import it to the _main game js file_ rather than the file being used for Scene, assuming it's different:

`import WeaponPlugin from 'phaser3-weapon-plugin';`

Note that this won't work:

`import { WeaponPlugin } from 'phaser3-weapon-plugin';`

This line does the work of the code which goes in the preload function, as quoted above and in the readme. I.e. it includes the code for the plugin in the game's code. The plugin still needs to be initialised and attached to the game's scene, the work which is done by this line in a non-Webpack project:

`this.sys.install('WeaponPlugin');`

The readme includes this alternative approach:

`var config = {`\n
    `scene: {`
        `create: create,`
        `plugins: [ 'WeaponPlugin' ],`
        `map: {`
            `'weapons': 'weapons'`
        `}`
    `}`
`};`

We had to adapt this slightly, to reflect the fact that we're using a separate Scene class rather than directing Phaser 3 to scene related functions. To load the plugin we have this in the **game** config object, not the similar object which is passed to the Scene class constructor (this took a little working out):

`const gameConfig = {`
  `width: 1536,`
  `height: 768,`
  `scene: SimpleScene,`
  `plugins: {`
    `scene: [`
      `{ key: 'weaponPlugin', plugin: WeaponPlugin, mapping: 'weapons' }`
    `]`
  `}`
`};`

Once this is included it is then possible to talk to the plugin to a scene with something like:

`var weapon = this.add.weapon(10, 'bullet');`
