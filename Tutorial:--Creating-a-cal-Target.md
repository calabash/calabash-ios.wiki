This tutorial describes how to create a _-cal target_.  We will create a new Xcode application target by duplicating an existing production target.  The _-cal target_ is exactly like the original production application except that it will link to the calabash.framework.   Linking the calabash.framework will start the Calabash iOS server when the _-cal target_ application is launched.

**Why a separate target?**

The Calabash server contains symbols and methods that will cause any application that links to it to _be rejected from the AppStore_.  A separate target with a different bundle identifier will ensure that you never accidently submit an application that has the Calabash server linked.

Some users like to have a physical and mental separation between their production and test applications.

| Starting Point | Completed | Video |
|----------------|-----------|-------|
| [ios-setup-example/master](https://github.com/calabash/ios-setup-examples/tree/master) | [demo/setup-cal-target-with-framework](https://github.com/calabash/ios-setup-examples/tree/demo/setup-cal-target-with-framework) | [screencast.com ~7 minutes](http://www.screencast.com/t/jxAA9eBNbu) |


### Step 1. Create the -cal Target

Right-click on the Production target and duplicate.

![00-duplicate-target](https://cloud.githubusercontent.com/assets/466104/10642073/6cfbd6cc-781c-11e5-91c5-ecb5dffc4a14.png "Duplicate Target: Step 1")


If you have an iPhone or iPad only app, you might see an alert like this one:

![01-duplicate-alert](https://cloud.githubusercontent.com/assets/466104/10642075/7079fd42-781c-11e5-9487-93deaf47c03b.png "Duplicate Target: Possible Alert")

If so, be sure to select "Duplicate Only".

#### 1.2 Rename with -cal

![02-rename-duplicate-target](https://cloud.githubusercontent.com/assets/466104/10642082/7998f5fe-781c-11e5-8cca-354c4651fc79.png "Duplicate Target: Rename with -cal")

#### 1.3 Change the bundle identifier

![03-change-bundle-identifier](https://cloud.githubusercontent.com/assets/466104/10642083/79b15a2c-781c-11e5-844a-92ebe29e6e9c.png "Duplicate Target: Change Bundle Identifier")

#### 1.4 Change the Info.plist

![04-change-info-plist](https://cloud.githubusercontent.com/assets/466104/10642086/79bf2580-781c-11e5-9415-0313ebfcfc51.png "Duplicate Target: Change the Info.plist")

#### 1.5 Delete duplicate Info.plist

![05-delete-duplicate-info-plist](https://cloud.githubusercontent.com/assets/466104/10642085/79bf10d6-781c-11e5-9e53-57935455b87e.png "Duplicate Target: Remove duplicate Info.plist")

### Step 2:  Create the -cal Scheme

![06-scheme-manage](https://cloud.githubusercontent.com/assets/466104/10642084/79bc4ca2-781c-11e5-86de-6fc8f25d45eb.png "Scheme: Manage Schemes")

#### 2.2 Set the Scheme name

Be sure to check both the "Show" and "Share" options.

![07-scheme-rename-and-share](https://cloud.githubusercontent.com/assets/466104/10642089/79c0e64a-781c-11e5-9e4e-25b91fa10d8c.png "Scheme: Rename and Share")

#### 2.3 Set Scheme Executable

This step may not be necessary.  You should confirm that the Executable for the -cal scheme is the -cal target.

![08-scheme-set-executable](https://cloud.githubusercontent.com/assets/466104/10642088/79c0ecee-781c-11e5-9d58-c74d6e6be25d.png "Scheme: Set the Executable")

### 3. Link CFNetwork.framework

If your production app does not already link the CFNetwork.framework, you must add it to the -cal target.  

![09-link-cfnetwork-0](https://cloud.githubusercontent.com/assets/466104/10642090/79c952b2-781c-11e5-83a1-17bcb8719b58.png "CFNetwork: Navigate to General Settings")

![10-link-cfnetwork-1](https://cloud.githubusercontent.com/assets/466104/10642091/79d07010-781c-11e5-84fa-da3bb2f9950e.png "CFNetwork: Link")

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

![11-add-calabash-framework-0](https://cloud.githubusercontent.com/assets/466104/10642093/79d66a42-781c-11e5-9d02-44dfd632245f.png "Add calabash.framework")

![12-add-calabash framework-1](https://cloud.githubusercontent.com/assets/466104/10642095/79d76b22-781c-11e5-8024-f9a051bc1e47.png "Add calabash.framework")

#### 4.3 Link the calabash.framework

![13-add-calabash framework-linker-flags](https://cloud.githubusercontent.com/assets/466104/10642096/79d8bc3e-781c-11e5-915f-6ed59eab6d53.png
 "Link the calabash.framework")

### 5. Build and Run

Be sure to select the _-cal target_ scheme.  You can target a simulator or physical device.

In your Xcode console you should see the following output - the exact content will differ by Calabash version:

```
2015-10-21 15:44:59.627 DEBUG CalabashServer:222 | Creating the server: <LPHTTPServer: 0x7f80b3d066e0>
2015-10-21 15:44:59.627 DEBUG CalabashServer:223 | Calabash iOS server version: CALABASH VERSION: 0.16.4
2015-10-21 15:44:59.627 DEBUG CalabashServer:226 | App Base SDK: iphonesimulator9.0
```



