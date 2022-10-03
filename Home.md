# WingetUI

**First of all... What is WingetUI?** WingetUI is an application whose main goal is to create a GUI Store for the most common CLI package managers for Windows, such as Winget and Scoop.

From here, you'll be able to download, install, upgrade and uninstall any software published on Winget or Scoop.

AppGet was supported in release 0.3, but since that project has been discontinued, the support has been removed.

**This project has no connection to the official Winget-CLI nor Scoop projects - it's completely unofficial.**

## Table of contents

 1. [WingetUI](#wingetui)</b><br>
    - [Overview](#wingetui)<br>
    - [How does it work (Nerd section)](#how-does-it-work-nerd-section)<br>
    - [Third-party libraries](#third-party-libraries)
 2. [Installation](#wingetui-installation)<br>
    - [Microsoft Store Installation](#microsoft-store-installation)<br>
    - [Legacy Installation](#legacy-installation)<br>
 3. [Running and building the source code](#running-and-building-the-source-code)
    - [Cloning the source code](#cloning-the-source-code)
    - [Installing dependencies](#installing-dependencies)
    - [Running the source code](#running-the-source-code)
    - [Building WingetUI from source](#building-wingetui-from-source)
 4. [Common Problems](#common-problems)

## How does it work (Nerd Section)
Since Microsoft does not allow third-party programs to modify any taskbar section to prevent people from tweaking Windows 11, using an app like [T-Clock](https://github.com/White-Tiger/T-Clock) wouldn't have worked, because the taskbar has been entirely rewritten <b>without room for the modifications.</b>. But there are alternatives if we realize that the taskbar is nothing more than a <b>borderless frameless window set to stay on the top</b>: 

Basically, WingetUI places a Frameless Borderless transparent window over the taskbar, and it raises the window continuously to prevent the taskbar from overlaying the clock. 

This is why Elevenclock can be customized and the system clock no, and also why every single function had to be reimplemented, like fullscreen hiding or following the taskbar on the top of the screen. And for positioning the clock, it is just maths. Calculating the coordinates taking in account other displays, monitor scaling variations and other stuff like that.

## Third-party libraries

WingetUI has been completely made using [Python 3.10](https://www.python.org/), and it uses some open-source libraries in order to work:
 -  [PyAutoGui](https://github.com/asweigart/pyautogui), to recreate <kbd>Win</kbd>+<kbd>N</kbd> and <kbd>Win</kbd>+<kbd>D</kbd> key presses
 -  [Win32mica](https://github.com/martinet101/pymica), to add the mica effect on the settings window. This module was made by me :)
 -  [PyWin32](https://github.com/mhammond/pywin32), bindings to the Win32 API, in order to detect full screen windows
 -  [PyQt5 (Qt)](https://www.qt.io/qt-for-python), to provide the Clock UI, the Settings Window UI and eventually the First Run UI
 -  [Psutil](https://github.com/giampaolo/psutil), to monitor WingetUI's memory usage and prevent memory leaks
 -  [PyInstaller](https://github.com/pyinstaller/pyinstaller), to build all this stuff in a single .exe file
 -  [PythonBlurBehind](https://github.com/Peticali/PythonBlurBehind), to give a nice acrylic background to the clock context menu
 - [Frameless Window](https://github.com/mustafaahci/FramelessWindow): Have nice dialogs and a nice frameless Settings window
 - [WNFUN](https://github.com/ionescu007/wnfun): Read the Windows Notification Facility from the Win32 API


<br><br>
_You have arrived at the end of the section. [Return to top](#wingetui)_
***
<br><br>


# WingetUI Installation
WingetUI is a software distributed, as most software is, prepackaged and with self-executable installers. On this page you will see the two most common installation methods and its steps.

## Microsoft Store installation
This is the <b>most recommended method</b>, due to its ease and security. You will need to have the latest version of the Microsoft Store and be running Windows 11 (any version).

1. Open this link: [WingetUI - Microsoft Store](https://somepythonthings.tk/redirect/?wingetuistore)
2. Click on the <kbd>Get it from Microsoft Store<b></b></kbd> button.
3. A popup will appear. Click on "Open Microsoft Store" (Note that this step might not be necessary depending on the browser)<br>
![](https://somepythonthings.tk/programs/wingetui/ms-store/chrome.png)
4. Click on the <kbd>Install</kbd> button and wait until the installation is done. WingetUI should start straightforward.<br>
![](https://somepythonthings.tk/programs/wingetui/ms-store/store.png)

## Legacy Installation
This install method is useful when you want to install WingetUI on a computer that does not have the Microsoft Store installed or that has no access to the internet. The process is _harder_ than the [Microsoft Store Installation](microsoft-store-installation), but it is still easy for an average user.

 1. Download WingetUI from the one of the following sources:
 - [MajorGeeks](https://m.majorgeeks.com/files/details/wingetui.html)<br>
 - [SoftPedia](https://www.softpedia.com/get/Desktop-Enhancements/Clocks-Time-Management/WingetUI.shtml)<br>
 - [Github Releases](https://tracker.iplocation.net/holc/latest)<br>
 - [SomePythonThings](https://www.somepythonthings.tk/programs/wingetui/#downloadSection)<br>

 2. Bypass Windows Defender Smartscreen by clicking on <kbd>More Info</kbd> and then on <kbd>Run anyway</kbd><br>
     ![Defender Smart Screen Installation Screen](https://github.com/martinet101/WingetUI/blob/main/media/smartscreen1.jpg?raw=true)&nbsp;![Defender Smart Screen Run Anyway Screen](https://github.com/martinet101/WingetUI/blob/main/media/smartscreen2.jpg?raw=true)<br><br>
 3. Install the program as normal:<br>![image](https://user-images.githubusercontent.com/53119851/166157099-0b67198b-9075-4e27-a9ef-6b98d9c229ba.png)<br><br>
 4. The clock should start automatically when the installation is finished.


<br><br>
_You have arrived at the end of the section. [Return to top](#wingetui)_
***
<br><br>


# Running and building the source code
Cloning the source code is useful to be able to test WingetUI's source code, to debug it, to modify it, and even to build your custom WingetUI version with your custom features or fixes. Though this steps are really intuitive and are the same that most software use, here are the detailed steps required to achieve that.

If you want to clone a specific version, you can download the source code in a zip file from [GitHub Releases](https://tracker.iplocation.net/holc)

## Cloning the source code

### Clone using git
1. Open a **Command Prompt** on a folder
2. Run the following command to clone the repository and access it:
```cmd
git clone https://github.com/martinet101/WingetUI && cd wingetui
```
**NOTE:** If you _want_ to use **PowerShell**, the command would be the following:
```powershell
git clone https://github.com/martinet101/WingetUI; cd wingetui
```
![image](https://user-images.githubusercontent.com/53119851/147467203-a23485ff-35e4-45df-bbad-63fba8395c5a.png)
<br><br>

### Clone manually
1. Open a browser and download the [source code](https://github.com/martinet101/WingetUI/archive/refs/heads/main.zip).
2. Extract the files into a new folder. To do this, you can use any zip extractor, such as 7-zip, Winzip, etc... Or even [SomePythonThings Zip Manager](https://somepythonthings-zip-manager-64bit.uptodown.com/windows) (haha little spam for you)
<br><br>

## Installing dependencies
Python 3.10 is required to run WingetUI. Other versions of python are **NOT** supported. You can download python from [here](https://www.python.org/downloads/windows/)

**NOTE:** The Microsoft Store Python _should_ work, but you **won't** be able to build WingetUI.

When Python 3.10 is installed:
1. Open the folder where the WingetUI source is located. Open the **ROOT** folder of the repo, **NOT** the folder where __init__.py is placed
2. Make sure you have `pip` installed. You can see how to install pip here: https://pip.pypa.io/en/stable/installation/
2. Open a Command Prompt or PowerShell window and run:
```powershell
pip install -r ./requirements.txt
```
3. Wait for it to finish
<br><br>

## Running the source code
1. Open the local repository folder and navigate to a subfolder named WingetUI
2. Open a Command Prompt or Powershell Window on that folder
3. Run the following command:
```powershell
python __init__.py
```
4. If everything works fine, WingetUI should launch. Nothing will be printed on-screen, to see the logs you'll need to right-click any clock -> <kbd>WingetUI settings</kbd> -> **Debugging information** -> <kbd>Open log</kbd> 
<br><br>
## Building WingetUI from source
1. Open the WingetUI local folder and navigate to the root folder of the repository
2. Run `build.bat` to build a standalone executable file. If the process finishes successfully, a file named `WingetUI.exe` will be generated on the same folder.
2. Run `build_debugging.bat` to build a debuggable executable. If the process finishes successfully, a folder named `__init__` will be generated on the same folder. Access this folder and run the file named `__init__.exe`. A console will appear and WingetUI will run in debugging mode


<br><br>
_You have arrived at the end of the section. [Return to top](#wingetui)_
***
<br><br>


# Common Problems

**Q: I am unable to install/update a certain Winget package**<br>
A: This is likely a winget-cli issue.<br>

**Q: Can WingetUI be in my language?**<br>
A: Not yet. See more details at https://github.com/martinet101/WingetUI/issues/67 <br>

**Q: My antivirus is telling me that WingetUI is a virus/My antivirus is uninstalling WingetUI/My browser is blocking WingetUI download**<br>
A: Just whitelist WingetUI on the antivirus quarantine box/antivirus settings<br>

**Q: Will Chocolatey be supported?**<br>
A: Maybe in the future. See more details at https://github.com/martinet101/WingetUI/issues/56<br>

**Q: Can I add "msstore" as a source for Winget?**<br>
A: This is not possible nor planned for the near future. See more details at https://github.com/martinet101/WingetUI/issues/87

