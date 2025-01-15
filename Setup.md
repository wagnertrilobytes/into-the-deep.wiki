> This guide will tell you how to go from 0 to 100 using this INTO THE DEEP (24-25) season's code. It will also assume you have Android Studio 2024.2.1 or newer installed.

## Steps

- Clone the repository from Android Studio by clicking "Get from VCS".
  - Set the URL to `https://github.com/wagnertrilobytes/into-the-deep`
- Sync with Gradle.
  - This project requires Gradle 8.3 or newer. It should be downloaded already by Android Studio but still.
  - This project also requires Java 17 or newer.
  - (Until I request the repository to be unblocked) You need to be connected to *not the district wifi*
- Connect your Control Hub to the computer with ADB or USB.
  - For ADB, turn the robot on.
  - Connect to the robot's network (ex: 12820-RC)
  - Open the Terminal
  - Run `cd AppData/Local/Android/Sdk/platform-tools`.
  - Run `adb connect 192.168.43.1` to actually establish the ADB connection to the robot.
- Press the Play button (green triangle) next to the words "TeamCode" in the top right.
- Allow it to finish installation.
  - Sometimes, the robot will seem to turn on, but this only happens before you see the "Installation finished in (time)" message.
- You're done. If you wanna make runtime changes, see [Sloth Load](https://github.com/wagnertrilobytes/into-the-deep/wiki/Sloth-Load).
