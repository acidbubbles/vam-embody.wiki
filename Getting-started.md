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

# Vive Trackers

You have two options to map your vive trackers; you can either use the wizard, or you can use the "Align All Vive Trackers" button in the [Trackers screen](https://github.com/acidbubbles/vam-embody/wiki/Trackers). If you do the wizard, you can always tweak your settings later.

If Natural Locomotion is installed, you will need to [follow these instructions](https://trello.com/c/KB0IqHb3/1253-note-on-vive-trackers-you-must-bind-them-in-steamvr-now-to-specific-roles-and-natural-locomotion-prevents-vam-from-seeing-them)

# Using the Wizard

There are a _ton_ of options in Embody, but you might not have the patience to learn them all. So, I've built a nice wizard that walks you through all available options, step by step.

You don't have to configure it all at once; start with the first steps, and skip what you're not interested in. Here's an overview of the wizard's goals:

1. **Record your height**, either using your current "floor height", or by leaving a controller on the floor, get a more precise measurement (recommended for full body tracking). This allows setting a [world scale](https://github.com/acidbubbles/vam-embody/wiki/World-scale) that makes your feet distance in VR the same as your actual height, making everything feel more natural.
2. **Map Vive trackers**. You will only see this step if Vive trackers are detected. Here the idea is fairly simple; you position yourself and when your record the position, Embody will remember where your trackers are in relation to the model. You can always tweak those settings in the [Tracker settings screen](https://github.com/acidbubbles/vam-embody/wiki/Trackers) to get them _just right_.
3. **Setup Snug**. For your first time using Embody, you might want to skip this and see how possession feels. If you try to touch your hips or abdomen, but see your hands far away from the model's body in VR, Snug can help with that. While the wizard walks you through automated steps to guess how your body compares to the VR body, you'll probably want to make adjustments in the [Snug settings screen](https://github.com/acidbubbles/vam-embody/wiki/Snug). There's a lot of options in there, but long story short, it simply checks what your size is, and the offset of your body center compared to the model. You'll see two rings for the head, chest, abdomen and hip; one of the ring is the VR body proportion, the other is yours. What Snug will do is simply check where your real hand is relative to your ring, and move it at the equivalent position on the model's ring.
4. **Save default profile**. This means every time you open a scene, your height, vice trackers map and snug profile will be used, so you don't have to go through the setup again.

You can run the wizard multiple times and/or make manual adjustments, this is really a question of preference.

# Presets

To make things quicker, there's a preset drop-down when you open Embody's UI. This allows you to quickly select a subset of modules for the purpose you need:

- **Native VaM possession**: This is the normal Virt-A-Mate possession. Head geometry will be hidden and the camera will be adjusted so it's better positioned. You need to activate VaM's possession to use this. To be honest, I don't expect anyone to need this.
- **Improved possession**: This is the default and recommended preset for most cases. This will adjust eyes "look at" so looking at mirrors will look back, and will adjust the world scale automatically. Use the Setup Wizard to measure your height, otherwise, eye distance will be used instead. This also precisely adjusts eyes to perfectly align with the model.
- **Snug**: This further builds on improved possession, but also adds body proportion adjustments to hands, so touching your own body will reflect correctly in the VR world. You must run the Setup Wizard after selecting this mode.
- **Passenger**: Instead of you possessing the VR model, the VR model will "possess you". This means that if the VR model is moving, e.g. with Timeline or animation patterns, your VR view will move. This can be an extremely satisfying experience, but can also make some people sick. Only try this if you are comfortable with VR camera movement.

# Leap Motion

The Leap Motion by [Ultraleap](https://www.ultraleap.com/) is an amazing piece of technology; you can stick it on your VR headset, and you get fingers tracking without motion controllers. It's a built-in VaM feature that's integrated into Embody. Keep in mind however that it only works within a fairly narrow angle in front of your VR headset. You'll also need to buy (or 3d print) an adapter to stick it on your VR headset.

To activate Leap Motion, you need to:

1. Install the latest driver. I recommend the [Gemini developer preview](https://developer.leapmotion.com/gemini-v5-preview/) because of its superior tracking.  Make sure the Leap Motion Control Panel is opened and working.
2. Activate Leap in Virt-A-Mate. You can see if it works by enabling Leap hands with Male hands model in the VR2 settings page. If you can't see your fingers working there, it won't work in Embody.
3. By default, Embody will connect with Leap for finger motion, but if you also want to use Leap Motion positioning, you need to toggle the option in Tracker settings, for Left Hand and Right Hand. There is also a preset that will do that for you.

# What's next?

I hope to see great scenes taking advantage of Embody, and if you like it or publish interesting videos, please let me know!