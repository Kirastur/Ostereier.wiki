# Overview
With HeliumBalloon, you can build balloons and let them follow the player like a pet (with rope). You can also combine them with other living entities to build e.g. a caged illager following you. With our integration you can use the balloons as eggs.

# Limitations
Ostereier uses only the _Falling Blocks_ from there. You can't use _Living Entites_ as eggs.

Falling Blocks can take no damage, So a left click on a Falling Block has no effect. You must set _editor.swapMouseButtonsForEggs_ to _true_ in the config (this is the default value), so you can use the right-mouse-click for removal.

Furthermore, HeliumBalloons have a delay for about 1 second until they will appear. So don't get impatient after placing an egg in the editor.

# Prerequisits
1. Install theHeliumBalloon  plugin. See https://www.spigotmc.org/resources/heliumballoon.95902
2. Verify that the _integration.heliumballoon_ configuration option is set to true in the ostereier's config.yml

# Features
Ostereier uses its own set of balloon template definitions. All balloon templates are stores in the file _balloons.yml_ in the ostereier's plugin directory. You cannot use balloon templates defined elswhere.

To use this template, go to the egg definition and set the _mode_ property to _BALLOON_. Then set the name of the balloon template as _ballon_ property.

# Example
First we design a balloon template which contains of a single falling block of material PUMPKIN (i know, it's not halloween, but it's only an example). This is named _demoegg1_:

    # balloos.yml
    templates:
        demoegg1:
            elements:
                egg:
                    material: PUMPKIN

Please see the [HeliumBalloon Wiki](https://github.com/Kirastur/HeliumBalloon/wiki) for a detail syntax description.

Then we use this balloon template to design a new egg and name it _demo5_:

    # eggs.yml
    demo5:
       mode: BALLOON
       balloon: demoegg1

The last thing to do is to include this egg into a ostereier template:

    # templates.yml
    template3:
       5:
          egg: demo5
          probability: 1
 
Now you can reload the config, enter the editor mode and place your egg.
