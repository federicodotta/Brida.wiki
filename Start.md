# Working with Brida

## Setting up your device

After the installation of Brida and of its requisites, in order to be able to use Brida (and also Frida) you have to run frida-server on your target device (if you are not inspecting an application running on your local operaing system) with root privileges. Alternately, if you have the IPA of your iOS application or the APK of your Android application, you can patch the it adding the Frida library, in order to be able to use Frida also on non-jailbroken/non-rooted devices.

### iOS

####  Setting up the mobile environment on a Jailbroken iOS device

1.	Download the right version of frida server from the [official repository](https://github.com/frida/frida/releases) (for example frida-server-XX.X.X-ios-arm64.xz if you have a 64-bit iOS device or frida-server-XX.X.X-ios-arm.xz otherwise)
2.	Copy the frida-server binary on the device using SCP (depending on Jailbreak mode, you may need to put frida-server in a binaries folder /bin, /sbin, /usr/bin, etc.)
3.	Execute the frida-server binary on the device using SSH
4.	The Frida client on your computer must be able to reach the Frida server on the mobile device. This task can be accomplished in two different ways:
	*	Via USB, simply connecting your iOS device to your computer (not all OSes are supported)
	*	Remotely. In this case you have to connect to your device using SSH, forwarding the local TCP port 27042. On Linux this task can be accomplished with the following command: "ssh -L 27042:127.0.0.1:27042 #IP_OF_IOS_DEVICE". On Windows you can use Putty and configure the connection as follows:

![start-1](https://github.com/federicodotta/Brida/blob/master/images/Start1.PNG)

The Frida server can be also installed from a Cydia repository, but we prefer to manually download the binary and upload it on the device to have more control over the process.

####  Setting up the mobile environment on a non-Jailbroken iOS device

**Additional requirements**: the IPA of the application and unfortunately a Mac computer

If you want to use Brida and Frida on a non-Jailbroken device you must have the IPA of the application. You need to patch the application with the Frida library ("Frida Gadget") and then install the patched application on your device. The most comfortable way to accomplish this task is to use the great [Objection](https://github.com/sensepost/objection) tool, released by Leon Jacobs. You can find a detailed guide on how patch the application [here](https://github.com/sensepost/objection/wiki/Patching-iOS-Applications).

After patching the application, you can install and execute it following [this guide](https://github.com/sensepost/objection/wiki/Running-Patched-iOS-Applications). 

After launching the application, it remains stucked waiting for Frida. Now you can follow the Brida spawn procedure, setting *re.frida.Gadget* as Application ID.

### Android

#### Setting up the mobile environment on a rooted Android device

1.	Download the right version of Frida server from the [official repository](https://github.com/frida/frida/releases) (frida-server-XX.X.X-android-arm64.xz if you have a 64-bit ARM Android device, frida-server-XX.X.X-android-arm.xz if you have a 32-bit ARM Android device, frida-server-XX.X.X-android-x86_64.xz if you have a 64-bit x86 Android device and frida-server-XX.X.X-android-x86_64.xz if you have a 32-bit x86 Android device)
2.	Copy the frida-server binary on the device using ADB
	1.	$ adb root
	2.	$ adb push frida-server /data/local/tmp/
	3.	$ adb shell "chmod 755 /data/local/tmp/frida-server"
3.	Execute the frida-server binary on the device using ADB
	$ adb shell “/data/local/tmp/frida-server &”
4.	The Frida client on your computer must be able to reach the Frida server on the mobile device. This task can be accomplished in two different ways:
	*	Via USB, simply connecting your iOS device to your computer
	*	Remotely. In this case you have to redirect some ports using adb:
		*	adb forward tcp:27042 tcp:27042
		*	adb forward tcp:27043 tcp:27043

####  Setting up the mobile environment on a non-rooted Android device

**Additional requirements**: the APK of the application

If you want to use Brida and Frida on a non-rooted device you must have the APK of the application. You need to patch the application with the Frida library ("Frida Gadget") and then install the patched application on your device. The most comfortable way to accomplish this task is to use the great [Objection](https://github.com/sensepost/objection) tool, released by Leon Jacobs. You can find a detailed guide on how patch the application [here](https://github.com/sensepost/objection/wiki/Patching-Android-Applications).

After patching the application, you can install it using adb ("adb install app-patched.apk").

After launching the application by clicking it in the device, it remains stucked waiting for Frida. Now you can follow the Brida spawn procedure, setting *re.frida.Gadget* as Application ID.

## Setting up Brida

Now that you have configured your testing environment, it’s time to configure Brida itself. Let’g go to the “Configurations” tab of Brida.

![start-2](https://github.com/federicodotta/Brida/blob/master/images/Start2.PNG)

Here, you have to input the following configuration parameters:

*	"Python binary path" is the path of the python binary. You can use Python 2.7 or Python 3.X
*	"Pyro host" and "Pyro port" are the host and port on which the Pyro server (used by Brida to bridge Burp Suite and Frida) will be started. In most case you can leave the default values and Pyro server will be started on localhost:9999.
* 	"frida-compile path" is the path of the binary of frida-compile. Brida uses a lot of Frida code and use frida-compile in order to make the user able to work on a small Frida JS file
*	"Frida JS files folder" is the path of the folder that contains Frida instrumentation JavaScript files, containing all Frida and Brida hooks and exports. To properly use Brida you have to use Brida default files (you can save those files using the "Load default JS files button") and add your own JS code to "brida.js" file. You don't need to edit other JS files but you can't remove them because they are used by Brida. We will explain it in more detail in a moment.
*	"Application ID (spawn) / PID (attach)": you have to insert application ID of the application you are going to analyze (if you want to spawn the application) or the PID of the application (if you want to attach to the application). We will explain in a moment how to obtain this information from the device. If you patched the application with the Frida gadget you have to insert the value *re.frida.Gadget*.
*	"Frida Remote"/"Frida USB"/"Frida Local": if you are using Frida USB mode of operation you have to select “Frida USB; if you are using SSH port forwarding mode you have to choose "Frida Remote"; if you are inspecting an application on you local operating system you have to choose "Frida Local".

####  Obtaining the Application ID of the target application (spawn mode)

*	**Android**: 
	-	frida-ps -Uai (assuming frida USB)
	-	You can extract that information from the APK of the application itself (file: AndroidManifest.xml (decoded), attribute *package* of tag *manifest*)
*	**iOS**: 
	-	frida-ps -Rai (assuming frida remote, but sometimes it does not work)
	-	You can extract that information from the IPA of the application itself (file: Payload/XXX.app/Info.plist, entry: CFBundleIdentifier)

**N.B.** If you are using frida gadget the PID is always *re.frida.Gadge*

####  Obtaining the PID of the target application (attach mode)

*	**Android**: 
	1.	Launch target application
	2.	frida-ps -U (assuming frida USB)
*	**iOS**: 
	1.	Launch target application
	2.	frida-ps -R (assuming frida remote)

#### Loading Brida JS files

Brida, in order to work properly, needs many Frida JS hooks packed in the following four JS files:

*	*brida.js*: this file import all the hooks from other JS files and it is the default location for the custom hooks/functions/exports of the user. This is the only file that the user usually should edit
*	*bridaFunctions.js*: this file includes all the hooks used by the various components of Brida engine
*	*androidDefaultHooks.js*: this file includes many hooks for Android to handle/bypass common security features that can be enabled in the "Hooks and functions" tab of Brida
*	*iosDefaultHooks.js*: this file includes many hooks for iOS to handle/bypass common security features that can be enabled in the "Hooks and functions" tab of Brida

All these files are compiled with frida-compile on compile&spawn/compile&attach operations and the resulting JS file is loaded in target process.

When the user start the analysis on a new application, he should click on "Load default JS files" to load these files in a target directory as follows:

![start-3](https://github.com/federicodotta/Brida/blob/master/images/Start3.PNG)

The user could add his own hooks/functions/exports to *brida.js* file and after closing and reopening Burp Suite he can use the "Select folder" button to load the edited Brida JS files.


## Start the analysis

![start-4](https://github.com/federicodotta/Brida/blob/master/images/Start4.PNG)

To execute our application with Brida we simply need to click first on "Start Server", which starts Pyro4 server, and then we have to click "Spawn application"/"Complie & Spanwn" if we want to spawn the application or "Attach application"/"Compile & Attach" if you want to attach to a running application. Brida uses frida-compile to allow the user to work on a "thin" JS file but consequently it need to compile his own JS files (copied using the "Load default JS files" button) before starting/attaching to the application. If the compiled JS file is not present in the working folder Brida automatically compiles before spawning/attaching. Then, if the user modifies one of the JS files and want to use his modifications he has to use on of the "Compile & ..." buttons. Otherwise older compiled file will be used (the user has the choice to recompiler or less because compilation requires many seconds and if the users did not modify anything it is a waste of time to recompile on any spawn/attach operation).

![start-5](https://github.com/federicodotta/Brida/blob/master/images/Start5.PNG)

From the same button panel we can:

1.	Kill or detach application
2.	Reload JS file without killing/detaching application (with or without recompilation)
3.	Detach ALL frida hooks (but it does not work always...)
4.	Clear Brida console

![start-6](https://github.com/federicodotta/Brida/blob/master/images/Start6.PNG)

Brida automatically remember the last configurations values beetween Burp Suite startup and shutdown. Anyhow, it can be usefull to save settings related to be able to save and reload settings when working with different projects. You can save and load settings using "Save settings to file" and "Load settings from file" buttons.