Calabash iOS supports running tests on physical devices. Executing a test on a physical device is quite easy, but there are a few things to be aware of.

1) Make sure the app you are running on device is properly linked with Calabash iOS (i.e., prints "Calabash Server" in the log).

2) Wifi must be enabled on the device. Write down its IP-address. Make sure you don't have any firewall or anti-virus software blocking communication between iDevice and Mac.

3) Finally, you must run cucumber with the DEVICE_ENDPOINT environment variable set to the ip of the device. Also, running cucumber with NO_LAUNCH=1 disables launch of simulator.

Example:
### (pre calabash-cucumber version 0.9.144)
You must manually (or otherwise) start the app

    NO_LAUNCH=1 DEVICE=iphone OS=ios5 DEVICE_ENDPOINT=http://192.168.1.37:37265 cucumber 

### (calabash-cucumber version: 0.9.144+ Usage)

Be sure sure you can actually deploy your app to your device using instruments.  You can do this by opening Xcode, selecting the device you want to deploy to (eg. iPhone, iPad) and then by holding the "Run" button down and selecting "Profile".  This will open instruments where you will be given a choice of templates.  Choose Automation. Upon doing that your app should have deployed and started on your device.  If that's the case, you are ready to go.  Otherwise, resolve any problems you come across if your app will not deploy to your device. 

Close Instruments. (Make sure there are no instruments processes running on your machine.)

With the app installed on your device from a previous step type the following from the command line.

    DEVICE_ENDPOINT=http://192.168.1.37:37265 BUNDLE_ID=com.mycompany.app DEVICE_TARGET=device cucumber

You might need to replace **device** with the **UDID of the device**

    DEVICE_ENDPOINT=http://192.168.1.37:37265 BUNDLE_ID=com.mycompany.app DEVICE_TARGET=longudidstringofyourdevicehere cucumber


This will open the installed app, and run your tests.  

In my experience, instruments (which is the tool that launches the app) has really poor error messages, and is not the most stable thing (particularly when running on real devices).

Things like:
    2013-05-21 13:23:35.897 instruments[8802:1207] Connection to the remote device lost while launching target. Aborting...
    2013-05-21 13:23:35.899 instruments[8802:1207] Recording cancelled : At least one target failed to launch; aborting run
    Instruments Trace Error : Failed to start trace.

This error is hard to say much about. I'd try 

1. reboot the device

2. make sure you can see the device from XCode "devices" (Cmd-2) and that it is "green"

3. make sure the app is installed on the device

4. Make sure you can run "profile" with automation from xcode

5. Make sure the device doesn't have an "auto-lock passcode lock"

6. Reboot your mac :)