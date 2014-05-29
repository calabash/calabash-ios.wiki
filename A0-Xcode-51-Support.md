### Building on Xcode 5.1

If you get an error compiling gherkin when trying to install the calabash-ios gem, try setting the `ARCHFLAGS` before installing:

```
ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future gem install calabash-cucumber
```

We have only seen this problem when using the Ruby that comes pre-installed with Mavericks.  

### Calabash + Xcode 5.1 + Physical Devices

We have encountered no issues running calabash against physical devices on Xcode 5.1.

### Calabash + Xcode 5.1 + iOS Simulator

Xcode 5.1 includes a new iOS Simulator and new instruments command line tools.

#### Check List for Testing against the iOS Simulator

1. Build and run your app on the simulator you want to run your features against (eg. iPhone 4in iOS 7.0)
2. Make sure that Settings.app > General > Accessibility > Accessibility Inspector is ON for the simulator you are targeting; turning on Accessibility on in a simulator will not necessarily turn on Accessibility in every simulator.  **UPDATE:** *this is no longer necessary in 0.9.169 or higher*.
3. Start cucumber or calabash console with the correct `DEVICE_TARGET`
    - `$ DEVICE_TARGET='iPad Retina (64-bit) - Simulator - iOS 7.0' cucumber`
    - `$ DEVICE_TARGET='iPhone Retina (4-inch) - Simulator - iOS 6.1' calabash-ios console`

#### Discussion

In Xcode 5.1 launching the iOS Simulator with instruments is not as stable as we would wish.  Our current work-around is to quit and relaunch the simulator _before_ every Scenario.  This is not a satisfying solution because it significantly slows down testing.  


Previously, the `SDK_VERSION` and `DEVICE` environmental variables were used to control which simulator was launched.  For example:

```
# launch iOS 6 ipad simulator
$ SDK_VERSION=6.0 DEVICE=ipad cucumber
```

We are deprecating `SDK_VERSION` environmental variable in 0.9.168.  To launch a specific device/iOS combination, set the `DEVICE_TARGET`.  Here are some examples:

```
# iPhone 3.5in iOS 6.1
$ DEVICE_TARGET='iPhone Retina (3.5-inch) - Simulator - iOS 6.1' cucumber 

# iPhone 4in iOS 7.1 64bit
$ DEVICE_TARGET='iPhone Retina (4-inch 64-bit) - Simulator - iOS 7.1' cucumber

# iPad retina iOS 7.0
$ DEVICE_TARGET='iPad Retina - Simulator - iOS 7.0' cucumber
```

The default behavior is to launch the iPhone 4in 7.1 simulator.

```
# the following are equivalent
$ cucumber
$ DEVICE_TARGET='iPhone Retina (4-inch) - Simulator - iOS 7.1' cucumber
```

***IMPORTANT:*** It is imperative that you build your app for the simulator you are targeting.  This is the most common mistake we see in requests for support. Please double-check that you have built your app for the correct simulator.

You can find a complete list of simulators and devices that are available on your machine by running:

```
$ instruments -s devices
```

### What about launching with sim-launcher?

In 0.9.168, you can still launch using sim-launcher:

```
# iPhone 3.5 iOS 6.1 (non retina)
$ SDK_VERSION=6.1 cucumber

# iPad iOS 6.1  (non retina)  
$ SDK_VERSION=6.1 DEVICE=ipad cucumber
```

However, we are not sure how long we will be able to officially support launching with sim-launcher. 
