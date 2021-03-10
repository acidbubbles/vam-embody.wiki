# How to get the plugin

Embody is still in early access. Subscribe on [Patreon](https://www.patreon.com/acidbubbles) to have a chance to try it while it's still under development!

Once you have the `AcidBubbles.Embody.0.var` file (where `0` is the version of the plugin, the higher the better), drop it in the `AddonPackages` folder.

# Adding Embody to a scene

Note that you can also open the scene provided in `AcidBubbles.EmbodyDemo.0.var`, which has a person atom, the plugin, mirrors already setup. If you need to add it manually:

1. Add a Person atom to your scene
2. Open the Plugins tab
3. Add the `Embody.cslist` plugin from the `AcidBubbles.Embody` package

# Activating Embody

To activate embody, you have multiple options:

1. Open Embody's custom UI in the Plugins tab, and click on the `Active` toggle. It should immediately enable possession (for the VR headset and motion controllers). That's it!
2. You can add a UIButton, and in the Triggers tab, add the Person/Embody/ToggleActive storable. That allows you to toggle Embody easily in your scene.
3. You can also use [Keybindings](https://hub.virtamate.com/resources/keybindings.4400/) to map a shortcut to Embody. This can be useful since you'll be able to toggle it on any scene without having to open the UI.

To exit Embody, you can either press <kbd>Esc</kbd> on your keyboard, or open the menu in VR. This will immediately exit Embody.

# Using the Wizard

There are a _ton_ of options in Embody, but you might not have the patience to learn them all. So, I've built a nice wizard that walks you through all available options, step by step.

You don't have to configure it all at once; start with the first steps, and skip what you're not interested in. Here's an overview of the wizard's goals:

1. **Record your height**, either using your current "floor height", or by leaving a controller on the floor, get a more precise measurement (recommended for full body tracking). This allows setting a [world scale](https://github.com/acidbubbles/vam-embody/wiki/World-scale) that makes your feet distance in VR the same as your actual height, making everything feel more natural.
2. **Map Vive trackers**. You will only see this step if Vive trackers are detected. Here the idea is fairly simple; you position yourself and when your record the position, Embody will remember where your trackers are in relation to the model. You can always tweak those settings in the [Tracker settings screen](https://github.com/acidbubbles/vam-embody/wiki/Trackers) to get them _just right_.
3. **Setup Snug**. For your first time using Embody, you might want to skip this and see how possession feels. If you try to touch your hips or abdomen, but see your hands far away from the model's body in VR, Snug can help with that. While the wizard walks you through automated steps to guess how your body compares to the VR body, you'll probably want to make adjustments in the [Snug settings screen](https://github.com/acidbubbles/vam-embody/wiki/Snug). There's a lot of options in there, but long story short, it simply checks what your size is, and the offset of your body center compared to the model. You'll see two rings for the head, chest, abdomen and hip; one of the ring is the VR body proportion, the other is yours. What Snug will do is simply check where your real hand is relative to your ring, and move it at the equivalent position on the model's ring.