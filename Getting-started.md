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