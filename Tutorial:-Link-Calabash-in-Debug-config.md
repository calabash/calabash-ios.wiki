This tutorial demonstrates how add the calabash.framework to your existing production app, but only when building the Debug configuration.  Linking the calabash.framework will start the Calabash iOS server when the Debug version of your app is launched.

This is approach has the advantage that it is extremely easy to setup and maintain.  There are a few things that make this approach unattractive.  The Calabash iOS server requires the CFNetwork.framework.  If your production app does not already link the CFNetwork.framework, this approach might not be for you.  Linking the calabash.framework to the Debug mode means that the Calabash iOS server will start every time you launch the app.  This might interfere with the normal behavior of your app.  In practice, we haven't seen any interference, but we think it is worth mentioning.


**Why load calabash.framework only in the Debug config?**

The Calabash server contains symbols and methods that will cause any application that links to it to _be rejected from the AppStore_.  By default, applications are archived for the App Store (and for distribution to beta testers) using a Release configuration.  By only linking the calabash.framework in the Debug configuration will ensure that you never accidently submit an application that has the Calabash server linked.

| Starting Point | Completed | Video |
|----------------|-----------|-------|
| [master](https://github.com/calabash/ios-setup-examples/tree/master) | [demo/debug-config](https://github.com/calabash/ios-setup-examples/tree/demo/debug-config) | [screencast.com ~3 minutes](http://www.screencast.com/t/BMAZ4wJRRlTy) |


### Step 1. Link CFNetwork

If your app already links CFNetwork.framework, you can skip this step.

![00-link-cfnetwork](https://cloud.githubusercontent.com/assets/466104/10648172/3ab9e1c4-783d-11e5-98ac-ccede00be0f4.png "Step 1: Link CFNetwork")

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

![01-link-calabash](https://cloud.githubusercontent.com/assets/466104/10648173/3ad117d6-783d-11e5-9de0-68966c65858b.png "Step 3: Link calabash.framework")

The linker flags are:

```
-ObjC -force_load "$(SOURCE_ROOT)/calabash.framework/calabash" -framework CFNetwork
```

If your app already links CFNetwork.framework, don't add "-framework CFNetwork".

### 4. Build and Run

Be sure that your Scheme runs the Debug configuration.  You can target a simulator or physical device.

![02-ensure-debug](https://cloud.githubusercontent.com/assets/466104/10648174/3ae8388a-783d-11e5-870f-7c10362cca5a.png "Step 4: Ensure Debug Configuration")

In your Xcode console you should see the following output - the exact content will differ by Calabash version:

```
DEBUG CalabashServer:222 | Creating the server: <LPHTTPServer: 0x7f80b3d066e0>
DEBUG CalabashServer:223 | Calabash iOS server version: CALABASH VERSION: 0.16.4
```


