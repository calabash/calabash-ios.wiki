## Calabash iOS 

Calabash iOS has two parts:

* the ruby client library - a ruby gem
* the calabash.framework - an Objective-C framework that embeds an HTTP server

In order for the calabash system to work, the calabash-ios gem and the calabash.framework versions must be compatible.

In general, when you update the calabash-ios gem, you should update the calabash.framework as well.

*****Most of the reported problems can be traced back to incompatible gem and framework versions.*****

We are requesting feedback on how we can improve the way we handle the gem and framework versions.

* https://github.com/calabash/calabash-ios/issues/275

## What version am I running?

```
# gem version
$ calabash-ios version
0.9.168
```

```
# calabash.framework version
# start your app manually in the simulator or from Xcode and then launch a console
$ calabash-ios console
> server_version['version']
0.9.168
```

## Is the gem compatible with the framework?

We are requesting feedback on strategies for improving how we check for compatibility.

* https://github.com/calabash/calabash-ios/issues/275

```
# start your app manually in the simulator or from Xcode and then launch a console
$ calabash-ios console
> server_version['version']
0.9.168
> Calabash::Cucumber::FRAMEWORK_VERSION
0.9.167
```

The `server_version['version']` must be greater that or equal ( >= ) to the `FRAMEWORK_VERSION`.


###### deprecation warning

We plan on replacing `Calabash::Cucumber::FRAMEWORK_VERSION` with another variable.


## Updating Calabash iOS

##### 1. update the calabash-ios gem

```
$ gem install calabash-cucumber
```

##### 2. update the calabash.framework

In the directory that contains the `calabash.framework` run the following:

```
$ calabash-ios download

----------Info----------
Found calabash.framework in /Users/krukow/github/talk.
Shall I delete it and download the latest matching version?
Please answer yes (y) or no (n)
y

----------Info----------
caution: excluded filename not matched:  __MACOSX/*
caution: excluded filename not matched:  calabash.framework/.DS_Store
----------------------------
```

##### 3. clean, rebuild, and check

1. do a deep clean of your Xcode project
    - use the Xcode _Project > Clean Build Folder... + Alt key_ or
    - use the key command _Shift + Option + Command + K_
    
2. remove any calabash targets from the simulator
    - 'Reset the Content and Settings' in the iOS Simulator or
    - remove the calabash targets manually
    
3. remove any calabash targets from physical devices

4. rebuild your calabash target

5. check your calabash gem and calabash framework versions

