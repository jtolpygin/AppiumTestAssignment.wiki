# Welcome to the AppiumTestAssignment wiki!

Tools which I use:
* [Visual Studio Professional 2013](https://www.visualstudio.com/downloads/)
* [Android Studio 2.3.3](https://developer.android.com/studio/index.html)
* [Appium](http://appium.io/)

## Additional setup for Android automation testing.
**Preparation**
> Windows hides many files and folders by default, preventing users from deleting or modifying files they shouldn’t touch. But you can make Windows show these hidden files by changing a single setting.
Click the “View” tab on File Explorer’s ribbon and click the “Hidden items” checkbox in the Show/hide section. File Explorer will immediately show hidden files and will remember this setting until you change it.

![](https://www.howtogeek.com/wp-content/uploads/2017/03/img_58b9e54560731.png)
***


1. Download the latest Java JDK [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 (accept the license agreement first). 
1. Set 'JAVA_HOME’ to be your JDK path. The bin in that directory should be added to your PATH variable.
1. Download and Install the [Android SDK](http://developer.android.com/sdk/index.html). Set the ANDROID_HOME environment variable to be your Android SDK path and add the tools and platform-tools folders to your PATH variable.
![](https://i.imgur.com/HMaem3q.png)
1. Open Android Studio and launch Andoid Virtual Device Manager*(AVD Manager).
![](https://i.imgur.com/0GJD1OC.png)
1. Create new Virtual device. I use Google Pixel 5" (Android 7.1.1 Nougat, API Level 25).
![](https://i.imgur.com/4r6L20Z.png)
1. Launch this AVD in the emulator.
1. Download and Install [Appium](http://appium.io/).
1. Start server with simple parameters.
![](https://i.imgur.com/VDwpVvw.png)
![](https://i.imgur.com/mbg73zU.png)
1. Open Command Prompt and verify that you have [ADB](https://developer.android.com/studio/command-line/adb.html) connection with your virtual Android device.
Use command _adb devices -l_
![](https://i.imgur.com/aBGnnja.png)
1. Clone or Download my solution from [Git repository](https://github.com/jtolpygin/AppiumTestAssignment.git). Open it at Visual Studio. Build and execute test scenarios.
***
* To execute automation on physical devices enable _developers mode_.
* Plug your phone with USB cable and check USB debugging mode - must be turned ON.
> I use APK Info for set testing app capabilities. APK Info for Android is a simple utility that allows you to view detailed information on all applications installed on your Android device.

