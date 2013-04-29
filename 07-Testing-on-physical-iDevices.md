Calabash iOS supports running tests on physical devices. Executing a test on a physical device is quite easy, but there are a few things to be aware of.

1) Make sure the app you are running on device is properly linked with Calabash iOS (i.e., prints "Calabash Server" in the log).

2) You must manually start the app. Calabash cannot automatically start your app on device yet. If you want a fully automated system you must use the [LessPainful device cloud](https://www.lesspainful.com/).

3) Wifi must be enabled on the device. Write down its IP-address. Make sure you don't have any firewall or anti-virus software blocking communication between iDevice and Mac.

4) Finally, you must run cucumber with the DEVICE_ENDPOINT environment variable set to the ip of the device. Also, running cucumber with NO_LAUNCH=1 disables launch of simulator.

Example:
### (pre calabash-cucumber version 0.9.144)

    NO_LAUNCH=1 DEVICE=iphone OS=ios5 DEVICE_ENDPOINT=http://192.168.1.37:37265 cucumber 

### (calabash-cucumber version: 0.9.144 Usage)

Be sure sure you can actually deploy your app to your device using instruments.  You can do this by opening Xcode, selecting the device you want to deploy to (eg. iPhone, iPad) and then by holding the "Run" button down and selecting "Profile".  This will open instruments where you will be given a choice of templates.  Choose Automation. Upon doing that your app should have deployed and started on your device.  If that's the case, you are ready to go.  Otherwise, resolve any problems you come across if your app will not deploy to your device. 

Close Instruments. (Make sure there are no instruments processes running on your machine.)

With the app installed on your device from a previous step type the following from the command line.

    DEVICE_ENDPOINT=http://192.168.1.37:37265 BUNDLE_ID=build/myApp-cal DEVICE_TARGET=device cucumber

This will open the installed app, and run your tests.  