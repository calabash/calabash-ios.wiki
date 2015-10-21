This tutorial describes how to create a _-cal target_.  We will create a new Xcode application target based off your existing production target.  The _-cal target_ is exactly like your original application except that it will contain an embedded Calabash iOS Server.

**Why a separate target?**

The Calabash server contains symbols and methods that will cause any application that links to it to _be rejected from the AppStore_.  A separate target with a different bundle identifier will ensure that you never accidently submit an application that has the Calabash server linked.

Some users like to have a physical and mental separation between their production and test applications.

| Starting Point | Completed | Video |
|----------------|-----------|-------|
| [ios-setup-example/master](https://github.com/calabash/ios-setup-examples/tree/master) | [demo/setup-cal-target-with-framework](https://github.com/calabash/ios-setup-examples/tree/demo/setup-cal-target-with-framework) | link |


### Step 1. Create the -cal Target

Right-click on the Production target and duplicate.

-> ![alt text](.readme-images/setup-cal-target/00-duplicate-target.png "Duplicate Target: Step 1") <-


If you have an iPhone or iPad only app, you might see an alert like this one:

-> ![alt text](.readme-images/setup-cal-target/01-duplicate-alert.png "Duplicate Target: Possible Alert") <-

If so, be sure to select "Duplicate Only".

#### 1.2 Rename with -cal

-> ![alt text](.readme-images/setup-cal-target/02-rename-duplicate-target.png "Duplicate Target: Rename with -cal") <-

#### 1.3 Change the bundle identifier

-> ![alt text](.readme-images/setup-cal-target/03-change-bundle-identifier.png "Duplicate Target: Change Bundle Identifier") <-

#### 1.4 Change the Info.plist

-> ![alt text](.readme-images/setup-cal-target/04-change-info-plist.png "Duplicate Target: Change the Info.plist") <-


#### 1.5 Delete duplicate Info.plist

-> ![alt text](.readme-images/setup-cal-target/05-delete-duplicate-info-plist.png "Duplicate Target: Remove duplicate Info.plist") <-

### Step 2:  Create the -cal Scheme

-> ![alt text](.readme-images/setup-cal-target/06-scheme-manage.png "Scheme: Manage Schemes") <-

#### 2.2 Set the Scheme name

Be sure to check both the "Show" and "Share" options.

-> ![alt text](.readme-images/setup-cal-target/07-scheme-rename-and-share.png "Scheme: Rename and Share") <-

#### 2.3 Set Scheme Executable


This step may not be necessary.  You should confirm that the Executable for the -cal scheme is the -cal target.

-> ![alt text](.readme-images/setup-cal-target/08-scheme-set-executable.png "Scheme: Set the Executable") <-

### 3. Link CFNetwork.framework

If your production app does not already link the CFNetwork.framework, you must add it to the -cal target.

-> ![alt text](.readme-images/setup-cal-target/09-link-CFNetwork-0.png "CFNetwork: Navigate to General Settings") <-

-> ![alt text](.readme-images/setup-cal-target/10-link-CFNetwork-1.png "CFNetwork: Link") <-

### 4. Link calabash.framework

Create a Gemfile in the same directory as your .xcodeproj:


```
source "https://rubygems.org"

gem "calabash-cucubmer", ">= 0.16", "< 2.0"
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


#### 4.2 Add the calabash.framework

Be sure to add the calabash.framework to _no targets_.

-> ![alt text](.readme-images/setup-cal-target/11-add-calabash-framework-0.png "Add calabash.framework") <-

-> ![alt text](.readme-images/setup-cal-target/12-add-calabash.framework-1.png "Add calabash.framework") <-

#### 4.3 Link the calabash.framework

-> ![alt text](.readme-images/setup-cal-target/13-add-calabash.framework-linker-flags.png
 "Link the calabash.framework") <-

### 5. Build and Run

Be sure to select the _-cal target_ scheme.  You can target a simulator or physical device.

In your Xcode console you should see the following output - the exact content will differ by Calabash version:

```
2015-10-21 15:44:59.627 DEBUG CalabashServer:222 | Creating the server: <LPHTTPServer: 0x7f80b3d066e0>
2015-10-21 15:44:59.627 DEBUG CalabashServer:223 | Calabash iOS server version: CALABASH VERSION: 0.16.4
2015-10-21 15:44:59.627 DEBUG CalabashServer:226 | App Base SDK: iphonesimulator9.0
```



