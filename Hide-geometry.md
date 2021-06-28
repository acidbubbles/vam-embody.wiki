![Hide Geometry Screen](https://i.imgur.com/i05T1il.png)

This will hide any clothing, face geometry and hair from the VR camera. This means you will still see them in mirrors, but they will not show up in front of your eyes during possession.

## Hair

Hair will be hidden if:

- It has no tags, or;
- It has the tag `head` or `face`, or;
- It does _not_ contain `arms`, `full body`, `genital`, `legs` or `torso` in it's label

## Clothing

Clothes will be hidden if:

- The label contains `eye`, `lashes`, `brows`, `hair`, `face`, `lips`, or;
- It has not tags, or;
- It has the tag `head` or `glasses`

## Geometry

This means the skin, eye, mouth etc. Some models may overwrite shaders or change materials, which will break this.

# History

This was originally a separate plugin: [Improved PoV](https://hub.virtamate.com/resources/improved-pov.102/)