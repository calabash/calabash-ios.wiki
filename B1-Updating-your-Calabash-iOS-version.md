Calabash iOS consists of two parts: The Ruby client library and the Objective-C server framework; and these need to match in versions. 

# Checking your current Calabash iOS
You can check your current client library version by doing

    krukow:~$ gem list calabash-cucumber

    *** LOCAL GEMS ***

    calabash-cucumber (0.9.140, 0.9.140.pre2, 0.9.139, 0.9.138, 0.9.136, 0.9.135, 0.9.134, 0.9.133, 0.9.132, 0.9.131, 0.9.130, 0.9.129, 0.9.128, 0.9.127, 0.9.126)

The left-most version is the one you're using (0.9.140 in the example).

It is not always required that the server and client versions are *exactly* the same. The file version.rb specifies the required server version for a particular client. You can see this from the console:

    krukow:~/github/talk$ calabash-ios console
    Running irb...
    irb(main):001:0> require 'calabash-cucumber/version'
    false
    irb(main):002:0> Calabash::Cucumber::VERSION
    "0.9.140"
    irb(main):003:0> Calabash::Cucumber::FRAMEWORK_VERSION
    "0.9.139"
    irb(main):004:0> client_version
    "0.9.140"
    irb(main):005:0> server_version
    {
                 "outcome" => "SUCCESS",
                "app_name" => "LPSimpleExample-cal",
        "simulator_device" => "iPhone",
             "iOS_version" => "5.1",
             "app_version" => "1.0",
                  "system" => "x86_64",
                  "app_id" => "com.lesspainful.example.LPSimpleExample-cal",
                 "version" => "0.9.139",
               "simulator" => "iPhone Simulator 369.2, iPhone OS 5.1 (iPhone/9B176)"
    }

# Updating Calabash iOS
The recommended procedure for updating is the following.

* Client library. 

Run the command

    krukow:~$ gem install calabash-cucumber

or possibly sudo gem update calabash-cucumber

* Server framework. From your project directory (which should already contain `calabash.framework`). 

Run the command:

    krukow:~/github/talk$ calabash-ios download

    ----------Info----------
    Found calabash.framework in /Users/krukow/github/talk.
    Shall I delete it and download the latest matching version?
    Please answer yes (y) or no (n)
    y

    ----------Info----------
    caution: excluded filename not matched:  __MACOSX/*
    caution: excluded filename not matched:  calabash.framework/.DS_Store
    ---------------------------

* Clean, rebuild, check. 

To test the update, clean/build your project, run in simulator and run the `server_version` command again to see server version.

Now iOS simulator *may cache* the old framework. If it does, clean the build folder (in Xcode, go to the Product menu, hold down alt key and select: Clean Build Folder...), and clear content and settings in simulator, then run again.  