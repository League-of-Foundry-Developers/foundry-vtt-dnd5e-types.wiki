## Core Assumptions:

- These are expected to be installed beside [`foundry-vtt-types`](https://github.com/League-of-Foundry-Developers/foundry-vtt-types).
- These do not fully type the methods marked private on Document classes, nor some of the private functions in the system files.

These are generated types created from the jsDoc of the system, as such they may be incomplete or just plain wrong. Please [open an issue](https://github.com/League-of-Foundry-Developers/foundry-vtt-dnd5e-types/issues/new/choose) if you find something about that. We recommend resorting to some [Declaration Merging](https://github.com/League-of-Foundry-Developers/foundry-vtt-types/wiki/A-Quick-Guide-to-Declaration-Merging) if you encounter issues as well.


## Installation & Setup
Instructions on the [readme](https://github.com/League-of-Foundry-Developers/foundry-vtt-dnd5e-types#installation)

## Using the Types

If that's set up, you should be able to access types for things like `Actor5e` and `Item5e` now. More importantly, the contents of collections like `game.actors.contents` will properly be typed as `Actor5e`. (Please take note of the [proper way to access `game`](https://github.com/League-of-Foundry-Developers/foundry-vtt-types/wiki/%5B0.8.x%5D-FAQ#why-cant-i-access-any-properties-on-game--canvas) from foundry-vtt-types)


### Item and Actor `type`

Actor5e and Item5e are complicated to type correctly because of the various `type`s they entail. Simply getting an `item` and then looking for its spell level isn't going to be good enough to satisfy typescript. 

![image](https://user-images.githubusercontent.com/7644614/125959565-4a3cef7e-990f-4af8-8f2a-824f01980fa5.png)

Instead you'll probably need to introduce some type guards now:

![image](https://user-images.githubusercontent.com/7644614/125959646-addc4118-b12b-467c-b40d-6db50f3e258c.png)

### The `DND5e` namespace

There is a namespace: `DND5e` which contains types for all of the 'string enumerables' that are defined in [dnd5e/config.js](https://gitlab.com/foundrynet/dnd5e/-/blob/master/module/config.js). These are not typescript enums as that would not correspond to the runtime types.

They are however useful types for prompting when doing things like this:

![image](https://user-images.githubusercontent.com/7644614/125961166-7eab4ad6-752c-411e-8d68-9b5d78ec73b7.png)
