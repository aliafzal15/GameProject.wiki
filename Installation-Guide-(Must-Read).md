# Installation Guide

## Having Eclipse 
* Mars, Neon, or which version contains Gradle project plugin
* Or Android Studio is also recommended

## Installing the Eclipse Plugin
* Start Eclipse, then select Help > Install New Software.
* Click Add, in the top-right corner.
* In the Add Repository dialog that appears, enter "ADT Plugin" for the Name and the following URL for the Location:
https://dl-ssl.google.com/android/eclipse/
If you have trouble acquiring the plugin, try using "http" in the Location URL, instead of "https" (https is preferred for security reasons).
* In the Available Software dialog, select the checkbox next to Developer Tools and click Next.
* In the next window, you'll see a list of the tools to be downloaded. Click Next.
* Read and accept the license agreements, then click Finish.
* If you get a security warning saying that the authenticity or validity of the software can't be established, click OK.
* When the installation completes, restart Eclipse.

##  Configure the ADT Plugin
Once Eclipse restarts, you must specify the location of your Android SDK directory:

* In the "Welcome to Android Development" window that appears, select Use existing SDKs.
* Browse and select the location of the Android SDK directory you recently downloaded and unpacked. Click Next.
* Your Eclipse IDE is now set up to develop Android apps, but you need to add the latest SDK platform tools and an Android platform to your environment.

## Adding Platforms and Packages
###Launch the SDK Manager.
* Window > Customize Perspective... (you will see Android and AVD Manager are disabled)
* Command Groups Availability > Android and AVD Manager > check
* Tool Bar Visibility > Android and AVD Manager > check

###The SDK Manager shows all the SDK packages available for you to add to your Android SDK. 
As a minimum configuration for your SDK, we recommend you install the following:
* The latest Tools packages (check the Tools folder).
* The latest version of Android (check the first Android folder).
* The Android Support Library (open the Extras folder and check Android Support Library).
* Once you've chosen your packages, click Install. The Android SDK Manager installs the selected packages into your Android SDK environment.

## Import Project
* Open Eclipse, File - Import
* Select Gradle Project - next - next 
* Define Project root directory to be GameProject\Gradle-Android-Libgdx. Toggle on "Add project to working sets"
* Finish
* You will see 4 projects are imported <br>
  _1. Android: AndroidLauncher where you lunch the game on android emulator_<br>
  _2. core: store all the source code._<br>
  _3. desktop: DesktopLauncher where you lunch the game on windows os. _<br>
  _4. tests: code for unit test._<br>

## Launch DesktopLauncher 
Make sure <b>Run Configuration</b> you already set working directory to be <b>${workspace_loc:android/assets}</b>
Then you are good to go!! 
:v: