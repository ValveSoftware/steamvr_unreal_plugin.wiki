This is the first release of the SteamVR Input Unreal Plugin. The goal of the plugin is to integrate SteamVR Input features in an intuitive and ease to use way for Unreal developers. With SteamVR Input developers can target one API that all the popular VR headsets can connect to and can support many different controllers with little to no code changes. The modern SteamVR Input Unreal Plugin manages three main things for developers: Unreal Input Action to SteamVR Input Action mapping, per controller type key bindings, and estimating what your hand looks like while using VR controllers. To show an example of these things there are two sample maps. One showing sample interactions with a SteamVR hand skeleton and one showing sample interactions with the skeleton from the Unreal VR Template. 

The sample content for this plugin has been built off the Unreal VR and Third Person templates with some custom assets. You can find the sample maps in /SteamVR Input Content/Sample/Maps

This initial version has the following features:
* Anim Graph nodes for access to Animation Poses from SteamVR's Skeletal Input (per hand joint positions / rotations)
* Blueprint node for access to SteamVR Skeletal Input summary data (hand finger curls / splays)
* Blueprint node for access to the new haptic action interface in SteamVR Input
* Generates a SteamVR App Manifest to individually identify your editor project to SteamVR
* Generates a SteamVR Input Action Manifest based on your Unreal Input Actions / Input Axis
* Generates a set of SteamVR Input Controller Binding Files based on your Unreal Input Mappings
* Automatically combines two Unreal Input Axis to one SteamVR Input Vector2 Action
* Adds additional per controller SteamVR keys for an array of popular controllers/buttons/interactions
* Still supports the Motion Controller abstraction keys
* No engine modification
* Full compatibility from UE 4.15 up to 4.22

Documentation up on the github wiki: https://github.com/ValveSoftware/steamvr_unreal_plugin/wiki

To report issues with the plugin see our github issues page here: https://github.com/ValveSoftware/steamvr_unreal_plugin/issues

While in alpha you can download the most recent releases from our github releases page here: https://github.com/ValveSoftware/steamvr_unreal_plugin/releases