1. Unpack the android sdk at <pre>/home/tlam/android-sdk-linux_x86</pre>
1. Add the android tools to your PATH <pre>
if [ -d /home/tlam/android-sdk-linux_x86/tools ] ; then
    PATH=/home/tlam/android-sdk-linux_x86/tools:"${PATH}"
fi
</pre>    
1. Update android from the terminal: <pre>
android update sdk --no-ui
</pre>