This tutorial demonstrates how add the calabash.framework to your existing production app by creating a new Calabash Xcode Build Configuration.  Linking the calabash.framework will start the Calabash iOS server when the Calabash version your app is launched.

This is approach as the advantage that it is easy to setup and maintain.  It also has the advantage of allowing you to set up Preprocessor Compiler Macros _for the Calabash builds only_.  Preprocessor macros allow you to add `#ifdef` statements to conditionally include or exclude blocks of code.

Using a Calabash Build Configuration is a happy medium between a separate -cal target and simply linking Calabash in the Debug Build Configuration.

This configuration was initially suggested by Jian Fang and David Siegel in his [Do you love Calabash iOS but hat that cal target?](http://fangmobile.com/2014/05/08/do-you-love-calabash-ios-but-hate-that-cal-second-target/) blog post.  Thanks!

**Why load calabash.framework only in the Calabash config?**

The Calabash server contains symbols and methods that will cause any application that links to it to _be rejected from the AppStore_.  By default, applications are archived for the App Store (and for distribution to beta testers) using a Release configuration.  By only linking the calabash.framework in the Debug configuration will ensure that you never accidently submit an application that has the Calabash server linked.

| Starting Point | Completed | Video |
|----------------|-----------|-------|
| [master](https://github.com/calabash/ios-setup-examples/tree/master) | [demo/calabash-config](https://github.com/calabash/ios-setup-examples/tree/demo/calabash-config) | [screencast.com ~5 minutes](http://www.screencast.com/t/kYszMwkF3SR) |


### Step 1. Create Calabash configuration

![00-calabash-config](https://cloud.githubusercontent.com/assets/466104/10657844/41e739b6-7891-11e5-8c9d-18139bdd067c.png "Duplicate Debug config")

===

![01-calabash-config](https://cloud.githubusercontent.com/assets/466104/10657845/41fc153e-7891-11e5-805f-32516daf117c.png "Rename to Calabash")
![02-calabash-link]

### Step 2. Download calabash.framework

Create a Gemfile in the same directory as your .xcodeproj:

```
source "https://rubygems.org"

gem "calabash-cucumber", ">= 0.16", "< 2.0"
```

Then execute the following commands in that directory:

```
$ bundle
$ bundle exec calabash-ios download

----------Info----------
caution: excluded filename not matched:  __MACOSX/*
caution: excluded filename not matched:  calabash.framework/.DS_Store
---------------------------
```

### 3. Link calabash.framework

If your Debug configuration already links CFNetwork.framework, you can skip the "-framework" and "CFNetwork" linker flags.

![02-calabash-link](https://cloud.githubusercontent.com/assets/466104/10657848/420be6b2-7891-11e5-823a-d227e8c3054f.png "Set Other Linker Flags")

These are the linker flags (exclude the "-framework CFNetwork" if your app already links CFNetwork).

```
-ObjC -force_load "$(SOURCE_ROOT)/calabash.framework/calabash" -framework CFNetwork
```

### 4. Create Calabash Scheme

![03-manage-schemes](https://cloud.githubusercontent.com/assets/466104/10657849/420c7186-7891-11e5-808c-d75d6f535c51.png "Manage Schemes")

===

![04-duplicate-scheme](https://cloud.githubusercontent.com/assets/466104/10657846/420937fa-7891-11e5-854e-c1870439ddb8.png "Duplicate Scheme")

===

![05-set-scheme-build-config](https://cloud.githubusercontent.com/assets/466104/10657847/420b7358-7891-11e5-9106-8a8a6353b1d5.png "Set Scheme Build Config")

===

![06-share-scheme](https://cloud.githubusercontent.com/assets/466104/10657850/42124e8a-7891-11e5-878a-431df87f4c4c.png  "Share Scheme")

===

### 5. Build and Run

Be sure that you have selected the Calabash configuration.  You can target a simulator or physical device.

In your Xcode console you should see the following output - the exact content will differ by Calabash version:

```
DEBUG CalabashServer:222 | Creating the server: <LPHTTPServer: 0x7f80b3d066e0>
DEBUG CalabashServer:223 | Calabash iOS server version: CALABASH VERSION: 0.16.4
DEBUG CalabashServer:226 | App Base SDK: iphonesimulator9.0
```

