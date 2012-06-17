Calabash iOS supports running tests on physical devices. Executing a test on a physical device is quite easy, but there are a few things to be aware of.

1) Make sure the app you are running on device is properly linked with Calabash iOS (i.e., prints "Calabash Server" in the log).

2) You must manually start the app. Calabash cannot automatically start your app on device yet. If you want a fully automated system you must use the [LessPainful device cloud](https://www.lesspainful.com/).

3) Wifi must be enabled on the device. Write down its IP-address. Make sure you don't have any firewall or anti-virus software blocking communication between iDevice and Mac.

4) Make sure accessibility/voiceover is enabled on device. (You can do this in the Settings app).

5) Finally, you must run cucumber with the DEVICE_ENDPOINT environment variable set to the ip of the device. Also, running cucumber with NO_LAUNCH=1 disables launch of simulator.

Example

    DEVICE=iphone OS=ios5 DEVICE_ENDPOINT=http://192.168.1.37:37265 cucumber 

