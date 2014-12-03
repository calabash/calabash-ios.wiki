**The topics on this page change regularly.  Beware of linking directly to topic headers.**

### 1. Enable Development After Upgrading Devices to 8.1.1

The `Settings.app > Developer` table view row disappears after updating to iOS 8.1.1.  The device will not be ready for Calabash testing until it has been _re-enabled_ for Development.  Open Xcode and navigate to the Devices window (Shift + Command + 2).  Wait for Xcode to finish copying symbols and then check the device's Settings.app for the Developer settings.

### 2. Errno::EINTR: Interrupted system call

See the discussion here:  https://github.com/calabash/run_loop/issues/35

*This is an active issue; no comprehensive solution exists yet.*

You can see this error if:

1. The bundle identifier is incorrect.
2. The device is not enabled for UIAutomation.  Starting in iOS 8, you must enable UIAutomation on the device using the switch in Settings.app > Developer > Enable UIAutomation.
3. The device is not enabled for development.  We have observed that devices can change from enabled to disabled for development when migrating from iOS 7 to iOS 8 and between iOS 8 betas. The best practice is to restart the device after migrating. See instructions below for verifying that your device is enabled using the Instruments.app.
4. The device should appear in Xcode's Devices window (Shift + Command + 2) without a yellow warning.
5. The device must appear in Xcode's Scheme > Target device list as eligible.   See below for a screenshot.

***

To work-around 3, 4, and 5, you can try plugging the problem device into another Mac that is running Yosemite and the latest (non-beta) version of Xcode.

##### Requesting Feedback

There is a simple, definitive test to determine if the Xcode toolchain or Calabash is blame. [1] Please report results in the run-loop GitHub issue. [2]

- [1] https://gist.github.com/jmoody/dad5466e4b9a2d456432 
- [2] https://github.com/calabash/run_loop/issues/35

##### Testing if the Device is Enabled for Development

1. Connect the device via USB.
2. Open Instruments.app for your current version of Xcode.
3. Select the Automation template
4. In the top left corner of the window, select your device and the a target application.

If your device is not enabled for development, Instruments.app will tell you to open Xcode to enable the device for development.

![image](https://cloud.githubusercontent.com/assets/466104/5137791/9fe3c6c8-7140-11e4-8282-7c6393d2ad7d.png)

***

##### Example of an Ineligible Device

![image](https://cloud.githubusercontent.com/assets/466104/5046957/86613332-6c10-11e4-8c9e-798381f25505.png)



