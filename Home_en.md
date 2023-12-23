# Honkai Star Rail - Auto Proxy
Image recognition-based automated game script, please have fun!

If you like this script, you can give me a "Star"~

__Below contents are translated by Chat-GPT__
![锄大地](https://github.com/DoctorReid/StarRailAutoProxy/blob/main/.github/wiki/draw_route.png)

# 0.Disclaimer

- The script only supports resolutions in the __16:9__ aspect ratio. It is theoretically compatible with resolutions starting from __1920x1080__ and above, as well as very low graphics settings. When the game resolution is lower than the display resolution, please use __windowed__ mode. The higher the graphics quality, the lower the probability of script errors.
- It is recommended to use a __ranged__ character as the team leader. Melee characters may occasionally deviate from the planned route and get stuck in obstacles or walls due to displacement during attacks.
- The current version has been mostly tested in __1920x1080 windowed__ mode, so issues may arise. Your feedback and testing are welcome.
- If the script fails to switch to the game window automatically or if there is no activity in the game, try running the script with __administrator__ privileges.
- he directory where the script is located must be entirely in __English__ and should not contain any Chinese or other languages.

# 1.Usage

## 1.1.By Source Code
Clone the repository or download the source code to your local machine and run it.

### Installing Dependencies
Run __install.bat__ to set up the environment. The script will create a __.env__ folder in the project directory, automatically download Python 3.11, and create the corresponding virtual environment.

If you prefer to use your own Python environment, you can modify the __local_python__ variable in the `run.bat` script.

### Running the Script
Simply run `run.bat` to start the script.

## 1.2.By Packaged Executable
Download the latest `StarRailAutoProxy-vX.Y.Z.zip` from the [Release page](https://github.com/DoctorReid/StarRailAutoProxy/releases), extract it, and run `StarRailAutoProxy.exe`.

## 1.3.Change Langauge
Choose your language in `Settings` and restart the script.

## 1.4.Calibration
When running the script for the first time, you need to [Calibrate](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E6%A0%A1%E5%87%86) to effectively control the character's rotation. If you modify any settings related to mouse sensitivity, you will need to perform calibration again.

## 1.5.Feature Overview
- [World Patrol](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E9%94%84%E5%A4%A7%E5%9C%B0) - The route has been updated to version 1.4.
- [World Patrol Recording](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E9%94%84%E5%9C%B0%E8%B7%AF%E7%BA%BF%E5%BD%95%E5%88%B6) - For developer use, the current star rail route is referenced from [Mihoyo Forum](https://www.miyoushe.com/sr/article/41494380) and generally does not require modification.
- [Settings](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E8%AE%BE%E7%BD%AE) - Modify your script settings as needed.

After running a feature, you need to stop it before switching to another feature.

## 1.6.Keyboard Shortcuts

- `F9` - Pause/Resume. Pressing this key will pause the script after completing the current smallest unit of operation. You may still see the character moving for a short period, but it should stop within 1 second. Press `F9` again to resume the script.
- `F10` - Stop. This will end the current feature.
- `F11` - Screenshot. Takes a screenshot of the current game window for development, debugging, or issue reporting purposes.
- `F12` - Log Mouse Position. Used for development purposes.

# 2.Issue Submission

If you encounter any issues or have any optimization suggestions, please feel free to submit them in the ISSUE section.

This script may not work properly in English mode because of `insufficient` test. 

Needs help for localization and test, contact with me if you want to contribute. 

Thanks in advance.