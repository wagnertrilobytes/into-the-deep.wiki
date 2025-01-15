> We use [Sloth Load](https://github.com/Dairy-Foundation/Sinister/tree/2.0-candidate) from [Dairy](https://repo.dairy.foundation/#/snapshots/dev/frozenmilk/sinister/Sloth) to improve build to ready (compile + upload + reboot) times from ~1+ minute(s) to 2 seconds. This is not an exaggeration.  

## Deployment

To deploy Sloth Load onto the robot in the case running the "Sloth Load" task in Android Studio doesn't work, upload using the "TeamCode" task first. It will have everything automatically setup with the run config file.  

## Usage

To see Sloth Load in action, make a change, and change the task in the top right of Android Studio from "TeamCode" to "Sloth Load". Press the Play button (green triangle) to upload. The robot will not restart or need to. Your code is automatically ready to run within 2 seconds.

## Applying Sloth Loaded changes

If you have some changes that you want to actually apply to the app, so they persist between reboots (ex: battery change or fatal errors), you just upload the code again using the "TeamCode" task.
