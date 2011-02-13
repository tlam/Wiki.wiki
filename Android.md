### Pre-requisites

* JAVA JDK: `sudo apt-get install openjdk-6-jdk`

### Setup

1. Unpack the android sdk at <pre>/home/tlam/android-sdk-linux_x86</pre>
1. Add the android tools to your PATH <pre>
if [ -d /home/tlam/android-sdk-linux_x86/tools ] ; then
    PATH=/home/tlam/android-sdk-linux_x86/tools:"${PATH}"
fi
</pre>    
1. Update android from the terminal, this should update your android targets: <pre>
android update sdk --no-ui
</pre>
1. The above operation takes a while to run, alternatively, open the android GUI by running `android` at the terminal
1. Select Available packages on the left panel and select the latest android SDK
1. Add the platform-tools to your PATH <pre>
if [ -d /home/tlam/android-sdk-linux_x86/platform-tools ] ; then
    PATH=/home/tlam/android-sdk-linux_x86/platform-tools:"${PATH}"
fi
</pre>
1. List all your android targets: <pre>
android list targets
</pre>
1. Create a new AVD, from the `android` GUI, select `Virtual Devices` from the left panel and click on `New...`
1. Build command from the project folder: <pre>
ant install
</pre>
1. Run the emulator in one shell: <pre>
emulator -avd linux_avd
</pre>
1. From a new shell, install the apk: <pre>
adb install HelloAndroid/bin/HelloAndroid-debug.apk
</pre>
1. If you want to reload the android app: <pre>
adb remount
adb install HelloAndroid/bin/HelloAndroid-debug.apk
</pre>

_Note: After launching the emulator, wait till the android screen shows up._
