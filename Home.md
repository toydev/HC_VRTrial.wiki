[日本語](HOME.ja)

# VR Trial plugin for Honey Come developer home
## Purposes
This project aims to

- Share basic knowledge of VR
  - It will be a success if even one person can feel the possibility of VR creation.
  - It would be even better if even just one person could feel that they can create VR plugin programs themselves.
- Providing a trial and error testing ground for sharing and solving VR plugin issues.
  - It will be a success if even one more person tackles the challenges of VR plugins.
  - It would be better if we could overcome the challenges of VR plugins.
- Provide a base for VR plugins
  - It will be a success if a VR plugin is created based on this.
  - It would be even better if some VR plugins suitable for the purpose were created.
  - It will be a great success if the era comes when all humans become VR programmers.

This project is not intended for practical use. It is important that the project be simple and compact.

----

## Git branch operation
I will organize special branch operations to keep IL2CPP compliance procedures organized and understandable.

Branches do not simply grow. I sometimes combine multiple commits, change the order of commits, and organize them.

----

## How to start development
### Prerequisite software
- Visual Studio Community 2022
   - separate components
     - .NET 6.0 runtime
- Honey Come
- (Optional) [Unity 2021.3.14f1](https://unity.com/ja/releases/editor/whats-new/2021.3.14)

----

### Preparation
- Define environment variables.

Used for BepInEx-related DLL references.

|Name|Content|Example|
|----|----|----|
|HC_VRTrial_GAME_HOME|Honey Come installation directory|C:\ILLGAMES\HoneyCome|

- Open HC_VRTrial/HC_VRTrial.sln and build with configurations "Debug" and "Any CPU".
- Run HC_VRTrial/Scripts/setup_debug_env.bat.

Copy the necessary files under HC_VRTrial_GAME_HOME and create a DLL symbolic link.
Once run, BepInEx will use the latest build of his DLL.

It can be canceled with clean_debug_env.bat.

## How to read the source
The main body of the VR plugin is under the HC_VRTrial/HC_VRTrial project. If you want to know the basics of how to make a VR plugin, read this.

HC_VRTrial/HC_VRTrial/Plugin.cs is the entry point for BepInEx Plugin, so we recommend reading from there.

The HC_VRTrial/SteamVRLib_XXX projects are the sources for using the SteamVR Plugin. This is a Unity project source with IL2CPP support.

Basically, the HC_VRTrial/SteamVRLib_XXX project group can be treated as a black box, but there are times when you cannot ignore it when solving a problem.
