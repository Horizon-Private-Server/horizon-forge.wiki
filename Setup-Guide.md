This page provides a step-by-step guide for setting up Forge on your machine.

Forge is supported on Windows, Linux, and Mac OSX.

# Table of Contents
- [Dependencies](#dependencies)
  - [Unity Editor](#1-unity-editor)
  - [Blender](#2-blender)
  - [Git](#3-git)
  - [.NET Core Runtime 3.1](#4-windows-only-net-core-desktop-runtime-31)
  - [Game ISOs](#5-ratchet-and-clank-isos)
- [Setup](#setup)
  - [Download Forge](#1-download-forge)
  - [Open Forge in Unity](#2-open-the-project-in-unity)
  - [Configure Forge](#3-configure-forge-settings)
  - [Import Assets](#4-importing-assets)

# Dependencies

## 1. Unity Editor

Horizon Forge runs inside of a specific version of the Unity Editor. To run Forge you must install the 2022.3.33f1 release of the Unity Editor.
You can find the installer for it [here](https://unity.com/releases/editor/archive).

You will also need to create a Unity account and a personal license. It's free. Download the [Unity Hub](https://unity.com/download) in order to activate your license and manage your different projects.

## 2. Blender

Forge relies on Blender 4.5 for many 3D model related operations. Though there is some flexibility in terms of which versions of Blender are supported, it is recommended to use version 4.5 as it is the last version of Blender to natively support Collada files.

### Windows

You can find the installer for Blender 4.5 [here](https://www.blender.org/download/releases/4-5/). You may also install Blender through Steam, if convenient.

### Linux

For Linux users, it is recommended to manually download and install blender alongside forge. This isn't required but it is the most reliable option.

```sh
cd ~/Desktop # or some directory of your choosing
wget https://download.blender.org/release/Blender4.5/blender-4.5.2-linux-x64.tar.xz
tar xf blender-4.5.2-linux-x64.tar.xz
rm -rf blender-4.5.2-linux-x64.tar.xz
chmod +x ./blender-4.5.2-linux-x64/blender
```

### Mac OSX

For Mac users, you may manually install Blender via their website. You will need to provide a path to Blender in forge. Typically that will be `/Applications/Blender.app/Contents/MacOS/Blender`.

> NOTE: There is a bug with Blender 4.1 that removes vertex colors from exported glb files. This breaks the rebuilding of the skymesh. This bug is fixed in 4.2.

## 3. Git

Git is required for Forge to manage some of its dependencies.

If on Windows please use this installer: [Git for Windows](https://gitforwindows.org/). After installation a reboot is required.

## 4. [WINDOWS ONLY] .NET Core Desktop Runtime 3.1

> NOTE: This is for Windows users only. If you are on Linux please skip to the next step.

An important piece of Forge runs on .NET Core 3.1. Please navigate [here](https://dotnet.microsoft.com/en-us/download/dotnet/3.1) and download the latest ".NET Desktop Runtime 3.1" x64 installer.

![chrome_2024-06-21_14-35-24](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/94420f78-29cf-47fc-9d0d-64c698a0c1e6)

## 5. Ratchet and Clank ISOs

Required ISOs
| Target Game   | Going Commando ISO  | UYA NTSC ISO | R&C3 PAL ISO | DEADLOCKED ISO |
| ------------- |:-------------------:|:------------:|:------------:|:--------------:|
| Ratchet and Clank 3/UYA | ❌ | ✅ | ✅ | ❌ |
| Ratchet: Deadlocked | ❌ | ❌ | ❌ | ✅ |

You must provide an ISO of the respective game you wish to make maps for. For R&C3/UYA you must provide an ISO for both versions of the game.

It's recommended that you provide an ISO for all games (GC, UYA, DL) so that you can extract the full library of assets to use in your custom maps.

The ISOs for each game can be ripped from your physical disk.

# Setup

## 1. Download Forge

Navigate to the [releases tab](https://github.com/Horizon-Private-Server/horizon-forge/releases/latest) and download the latest `forge.zip` and either `tools-windows.zip`, `tools-linux.zip`, or `tools-macosx.zip` depending on your OS.

Unzip `forge.zip` into a directory of your choosing. We **highly** recommend placing the directory on an SSD as Forge uses a lot of file operations when building maps.

Once done, you should have a directory inside that looks like this:
![setup-part0](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/43f0974b-5d6b-4242-9efa-bee73d2c71fb)


Go ahead and unzip the `tools-*.zip` file into the directory shown above. The result should be a newly created `tools` directory like so:
![setup-part1](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/36477925-e0f8-4f2e-9098-a7d47ef69510)

## 1.5 [LINUX/MAC ONLY] Configure the tools

If on Linux or Mac OS, you must allow some of the tools files to be executed. You may open a terminal in the new `tools` directory and run the following commands:

```sh
chmod +x ./packer/DL.Level
chmod +x ./wrench/wrenchbuild
```

If on Mac OSX, you will also have to run the following command to tell your machine to trust the executables. This will prompt you for your password.

```sh
sudo xattr -r -d com.apple.quarantine .
```

## 2. Open the project in Unity

Either inside of Unity Hub or the Editor, open the newly created directory that contains the `Assets`, `Packages`, `ProjectSettings`, and `tools` directories. Let Unity import the project for the first time.

![setup-part2](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/ab21f088-0568-4342-a6df-eb2cac09a0d9)

## 3. Configure Forge Settings

After the editor has loaded, you will be greeted with a first-time startup window asking you to complete a few things. Step 1 you should have already completed successfully. That's the [dependencies step](#dependencies) above.

#### If you are on Linux or Mac OSX you will have to provide a path to your blender executable.

![setup-part3](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/7604ec56-8b8f-486e-bf75-8f52e19d2c15)

The next step is to point forge to your "clean" unmodified copies of Going Commando (NTSC), Up Your Arsenal (NTSC), Ratchet and Clank 3 (PAL), and Deadlocked (NTSC).

ISOs for both UYA (NTSC) and R&C3 (PAL) are only recommended if you plan on creating custom maps for those games. If you only plan on creating maps for Deadlocked, then only one of UYA/R&C3 ISO is necessary for asset importing.
> NOTE: Deadlocked must be the NTSC version. Gladiator is not supported.

![setup-part4](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/ebabd5b8-d8c1-485c-9089-da01ac9c89a6)

## 4. Importing Assets

Once you've provided the path to each ISO, you may begin importing all assets into Forge for use later in your custom maps.

Alternatively, you may choose to skip this step. Though we do not recommend you do.

![setup-part5](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/adb76d30-3b53-4eff-9706-3ea7b179c88f)

This process will take awhile. Once done you will be ready to begin making your first custom map. If you wish to learn more about how to do that, please refer to [[the creating a new custom map guide|Getting Started]].