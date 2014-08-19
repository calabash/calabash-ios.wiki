## Calabash iOS 

Calabash iOS has two parts:

* the ruby client library - a ruby gem
* the calabash.framework - an Objective-C framework that embeds an HTTP server

In order for the calabash system to work, the calabash-ios gem and the calabash.framework versions must be compatible.

In general, when you update the calabash-ios gem, you should update the calabash.framework as well.

_**Most of the reported problems can be traced back to incompatible gem and framework versions.**_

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

```
# start your app manually in the simulator or from Xcode and then launch a console
$ calabash-ios console
> server_version['version']
0.9.168
> Calabash::Cucumber::MIN_SERVER_VERSION
0.9.167
```

The `server_version['version']` must be greater than or equal ( >= ) to the `MIN_SERVER_VERSION`.

Starting in version 0.9.169, Calabash will perform a runtime check to see if your server version is compatible with the gem version.  Keep an eye out for warnings like this:

```
WARN: server version is not compatible with gem version
please update your server and gem
       gem version: '0.9.169'
min server version: '0.9.169'
    server version: '0.9.167'
```

Also starting 0.9.169, the calabash.framework has two ways of reporting its version.  You can do a visual check by looking at the Versions directory.

```
$ tree calabash.framework
calabash.framework
├── Headers -> Versions/Current/Headers
├── Resources -> Versions/Current/Resources
├── Versions
│   ├── 0.9.169 -> A
```

Or you can use the calabash.framework/Resources/version program.

```
$ calabash.framework/Resources/version
0.9.169
```

This will tell you what version you have _downloaded_.  It will _not_ tell you what version of the framework is linked in your application.  Use the calabash console + `server_version['version']` to see what version is linked to your application.  If the linked version is not compatible with the gem version, follow the directions below to update your application.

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

