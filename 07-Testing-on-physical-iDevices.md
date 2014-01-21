Calabash iOS supports running tests on physical devices. Executing a test on a physical device is quite easy, but there are a few things to be aware of.

1) Make sure the app you are running on device is installed on the device and is properly linked with Calabash iOS (i.e., prints "Calabash Server" in the log).

2) Wifi must be enabled on the device. Write down its IP-address. Make sure you don't have any firewall or anti-virus software blocking communication between iDevice and Mac.

3) Finally, you must run cucumber with the DEVICE_ENDPOINT environment variable set to http://ip:37265, where ip is the WiFi IP address of the device. 

##### IMPORTANT NOTE

The version of Instruments that ships with Xcode 5 does not allow testing on devices running iOS 5.

### From Calabash iOS version 0.9.153 and above

You should set BUNDLE_ID=com.mycompany.app where you replace com.mycompany.app with the CFBundleIdentifier of your app (which is listed in it's Info.plist). Note, if Calabash is able to detect the App-bundle path for your app, it will try to also detect the bundle id, so this may not be strictly necessary. 

By default Calabash will run on the simulator, but this can be overridden by setting DEVICE_TARGET=device or DEVICE_TARGET=<udid-of-a-connected-device>.

For example with calabash-ios-example, I can run like this

    DEVICE_TARGET=device DEVICE_ENDPOINT=http://10.0.1.56:37265 cucumber

Replace "10.0.1.56" with the WiFi IP address of your device. If you have several devices connected you can select the device by setting DEVICE_TARGET=udid where udid can be found in Xcode in Organizer by clicking the device. It has the name Identifier in Xcode. 

To setup a console

    ➜  calabash-ios-example git:(master) ✗ DEVICE_TARGET=device DEVICE_ENDPOINT=http://10.0.1.56:37265 calabash-ios console
    Running irb...    
    irb(main):001:0> start_test_server_in_background

    ### Starting on a7606acca52d023d1ea2b3eb9f8e77fdf5ef5364 App: com.lesspainful.example.LPSimpleExample-cal ###
    #<Calabash::Cucumber::Launcher:0x007f92dc5f4490 @run_loop={:pid=>65431, :udid=>"a7606acca52d023d1ea2b3eb9f8e77fdf5ef5364", :app=>"com.lesspainful.example.LPSimpleExample-cal", :repl_path=>"/var/folders/j8/g6wblrl552zfjqrsl5p6fd9m0000gn/T/run_loop20130909-65401-dhaor8/repl-cmd.txt", :log_file=>"/var/folders/j8/g6wblrl552zfjqrsl5p6fd9m0000gn/T/run_loop20130909-65401-dhaor8/run_loop.out", :results_dir=>"/var/folders/j8/g6wblrl552zfjqrsl5p6fd9m0000gn/T/run_loop20130909-65401-dhaor8", :initial_offset=>145}, @device=#<Calabash::Cucumber::Device:0x007f92dc614ee8 @endpoint=#<URI::HTTP:0x007f92dc60c810 URL:http://10.0.1.56:37265>, @system="iPad2,5", @device_family="iPad", @simulator_details="", @ios_version="7.0", @framework_version="0.9.153">>
    
Example:
### (calabash-cucumber version: 0.9.144+ Usage)

With the app installed on your device from a previous step type the following from the command line.

    DEVICE_ENDPOINT=http://192.168.1.37:37265 BUNDLE_ID=com.mycompany.app cucumber

or

    DEVICE_ENDPOINT=http://192.168.1.37:37265 BUNDLE_ID=com.mycompany.app calabash-ios console

Replace "192.168.1.37" with the WiFi IP address of your device. If you have several devices connected you can select the device by setting DEVICE_TARGET=udid where udid can be found in Xcode in Organizer by clicking the device. It has the name Identifier in Xcode. 


### (pre calabash-cucumber version 0.9.144)
You must manually (or otherwise) start the app

    NO_LAUNCH=1 DEVICE=iphone OS=ios5 DEVICE_ENDPOINT=http://192.168.1.37:37265 cucumber 


### Troubleshooting

In my experience, instruments (which is the tool that launches the app) has really poor error messages, and is not the most stable thing.

To get more info, set the environment variable DEBUG=1. Notice there is an instruments command printed. Try running that. Also include the DEBUG=1 output when posting questions to the discussion group.


Things like:
    2013-05-21 13:23:35.897 instruments[8802:1207] Connection to the remote device lost while launching target. Aborting...
    2013-05-21 13:23:35.899 instruments[8802:1207] Recording cancelled : At least one target failed to launch; aborting run
    Instruments Trace Error : Failed to start trace.

I'd try 

1. reboot the device

2. make sure you can see the device from XCode "devices" (Cmd-2) and that it is "green"

3. make sure the app is installed on the device

4. Make sure you can run "profile" with automation from xcode

5. Make sure the device doesn't have an "auto-lock passcode lock"

6. Reboot your mac :)

