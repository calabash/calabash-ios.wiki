Calabash iOS consists of two parts: The Ruby client library and the Objective-C server framework; and these need to match in versions. 

# Checking your current Calabash iOS
You can check your current client library version by doing

    krukow:~$ gem list calabash-cucumber
    
    *** LOCAL GEMS ***
    
    calabash-cucumber (0.9.74, 0.9.72, 0.9.70, 0.9.69, 0.9.68)

The left-most version is the one you're using (0.9.74 in the example).

You can check your current server framework version by starting you -cal target in the iOS Simulator and running the command:

    krukow:~$ curl http://localhost:37265/version
    {"version":"0.9.74","outcome":"SUCCESS"}

(This works from version 0.9.72 and above, so if noting is returned either server isn't running or you have a version less than 0.9.72).

It is not always required that the server and client versions are exactly the same. The file [version.rb](https://github.com/calabash/calabash-ios/blob/master/calabash-cucumber/lib/calabash-cucumber/version.rb) specifies the required server version for a particular client. You can see this from the console:

    krukow:~/tmp$ calabash-ios console
    Running irb with ./.irbrc...
    irb(main):001:0> require 'calabash-cucumber/version'
    => true
    irb(main):002:0> Calabash::Cucumber::VERSION
    => "0.9.74"
    irb(main):003:0> Calabash::Cucumber::FRAMEWORK_VERSION
    => "0.9.74"

# Updating Calabash iOS
The recommended procedure for updating is the following.

1. Client library. Run the command

    sudo gem update calabash-cucumber
    krukow:~$ sudo gem update calabash-cucumber
    Password:
    Updating installed gems
    ...

2. Server framework. From your project directory (which should already contain `calabash.framework`). 

Run the command:

    krukow:~/github/talk$ calabash-ios download
    ----------Info----------
    Found calabash.framework in /Users/krukow/github/talk.
    Shall I delete it and download the latest matching version?
    Please answer yes (y) or no (n)
    y
    
    ----------Info----------
    Did not find calabash.framework. I'll download it...'
    http://cloud.github.com/downloads/calabash/calabash-ios/calabash.framework-0.9.74.zip
    ...
    Download done: calabash.framework. Unzipping...
    ---------------------------

3. Clean, rebuild, check. 

To test the update, clean/build your project, run in simulator and run the `curl` command again to see server version.

Now iOS simulator *may cache* the old framework. If it does, clean the build folder (in Xcode, go to the Product menu, hold down alt key and select: Clean Build Folder...), and clear content and settings in simulator, then run again.  