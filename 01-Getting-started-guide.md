This guide gives an introduction to writing and running tests with Calabash iOS.
You must first have successfully completed the installation guide at

[https://github.com/calabash/calabash-ios](https://github.com/calabash/calabash-ios)

Familiarity with the [Cucumber tool](http://cukes.info) is helpful, 
but shouldn't be absolutely necessary.

Exploring the sample application (or your app).
-----------------------------------------------

From Xcode, start your app with the -cal scheme in iOS simulator.  Alternatively if you
want to start with the sample app, make sure you clone the git repository

[calabash/calabash-ios-example](https://github.com/calabash/calabash-ios-example)
 
and open the LPSimpleExample Xcode project.

### Run it
Select the -cal scheme and do CMD-R to run. 
Look at the log output and verify that you see:

    LPSimpleExample[11298:13703] HTTPServer: Started HTTP server on port 37265

If that message is there, you're good to go.

### Writing tests.

Test are run using [Cucumber](http://cukes.info/) and written in a
special and particularly readable language: Gherkin.

In your project directory you can run the following command to 
setup a features directory for your tests (if you didn't already 
do this in the installation phase).

    krukow:~/tmp/sample$ calabash-ios gen
    
    ----------Question----------
    I'm about to create a subdirectory called features.
    features will contain all your calabash tests.
    Please hit return to confirm that's what you want.
    ---------------------------

    <RETURN>

    ----------Info----------
    features subdirectory created. 
    Try executing 

    DEVICE=iphone OS=ios5 cucumber

     (replace ios5 with ios4 if running iOS 4.x simulator.
    Replace iphone with ipad if running iPad simulator.).
    ---------------------------

This generated a features skeleton dir for your tests:

    krukow:~/tmp/sample$ tree -L 1 features/
    features/
    ├── my_first.feature
    ├── step_definitions
    └── support

This step also copies the scripts for interactive exploration and test into your working directory (see below).

##Enabling accessibility on iOS Simulator
Calabash iOS tests use the iOS built in accessibility features (VoiceOver) to find elements in your user interfaces. While not strictly necessary, to use Calabash iOS efficiently you should enable accessibility in the iOS Simulator (or VoiceOver if you are using physical devices).

You have have calabash-ios do this for you:

    krukow:~/tmp/sample$ calabash-ios sim acc

Verify that accessibility is enabled: Start iOS Simulator.
In simulator go to Settings > General > Accessibility it should be on.

For more information about using accessibility, see 
the section "Setting accessibility labels" below.

##Running your tests
Now try running the feature my_first.feature with cucumber 
(default is DEVICE=iphone so you don't actually have to say that).

    krukow:~/tmp/sample$ OS=ios5 cucumber 
    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly

      Scenario: Example steps    # features/my_first.feature:6    
      -------------------------------------
      Auto detected APP_BUNDLE_PATH:

      APP_BUNDLE_PATH=/Users/krukow/Library/Developer/Xcode/DerivedData/sample-crhuosfdahhfvobnrumhlsmcvxua/Build/Products/Calabash-iphonesimulator/sample.app

      Please verify!
      If this is wrong please set it as APP_BUNDLE_PATH in features/support/launch.rb
      -------------------------------------
      Ping http://localhost:37265/...

        Given the app is running # calabash-cucumber-0.9.23/lib/calabash-cucumber/calabash_steps.rb:6
        Then take picture        # calabash-cucumber-0.9.23/lib/calabash-cucumber/calabash_steps.rb:176
          Saved screenshot: screenshot_8.png

      1 scenario (1 passed)
      2 steps (2 passed)
      0m2.215s
      krukow:~/tmp/test$ open screenshot_8.png

If everything went well it should have started the iOS simulator with your app and taken a screenshot (saved as screenshot_8.png). Obviously we'd want to do more than just screenshotting.
We'll get to that next!

If something went wrong it is most likely because your XCode is building your app in a non-expected location. The default location is `~/Library/Developer/Xcode/DerivedData/??/Build/Products/Calabash-iphonesimulator/??.app`. If you are building to another location you need to open 
the file `features/support/launch.rb` and comment-in `APP_BUNDLE_PATH` and set it the path where Xcode placed your built .app folder.

### Resetting app data between scenarios

Often you'd want to reset app data between scenarios. This is a new feature from version 0.9.48. To be backwards compatible, however, it is not enabled by default, and is opt in. To enable use

     RESET_BETWEEN_SCENARIOS=1 OS=ios5 cucumber

### Running without automatic launch

Sometimes when developing tests it is preferable to not have calabash launch simulator (and instead launch it manually and keep it running between tests).  You can set the environment variable `NO_LAUNCH=1` when running to do this:

    krukow:~/tmp/sample$ OS=ios5 NO_LAUNCH=1 cucumber

## Using the predefined steps

Take a look at the file `features/my_first.feature`:

    krukow:~/tmp/sample$ cat features/my_first.feature 
    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly

    Scenario: Example steps
      Given the app is running
        Then take picture

This feature has a single scenario (Example steps) which should correspond to a use case.
Right now it just takes a screenshot using the predefined step `take picture`.
Let's change it to touch the tab bar button `Second` using the predefined step `I touch "..."`.

    krukow:~/tmp/sample$ cat features/my_first.feature 
    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly

    Scenario: Example steps
      Given the app is running
        Then I touch "Second"
        And take picture

and run

    krukow:~/tmp/sample$ OS=ios5 NO_LAUNCH=1 cucumber features/my_first.feature 
    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly

      Scenario: Example steps    # features/my_first.feature:6
        Given the app is running # calabash-cucumber-0.9.23/lib/calabash-cucumber/calabash_steps.rb:6
        Then I touch "Second"    # calabash-cucumber-0.9.23/lib/calabash-cucumber/calabash_steps.rb:17
        And take picture         # calabash-cucumber-0.9.23/lib/calabash-cucumber/calabash_steps.rb:176
          Saved screenshot: screenshot_9.png

    1 scenario (1 passed)
    3 steps (3 passed)
    0m1.153s


You can continue in this fashion using the predefined steps defined in Calabash.
They are documented here:

[Predefined steps](02-Predefined-steps)

### Explore interactively!

A nice way to use calabash is to explore it interactively.
The easy way is to just run one of the irb scripts: `irb_ios4.sh` or
`irb_ios5.sh`. When you ran `calabash gen` it should have copied those
shell scripts into your project folder.

Try starting your app using the -cal scheme from Xcode and then run the script irb_ios5.sh.
This will give you a Calabash console (it is just a Ruby irb with calabash loaded).

From this console you can explore your application interactively.

You can query, touch, scroll, etc from the irb session. You'll see how below.
This also serves as an introduction for the APIs that are available when writing custom 
steps as described in [03-Writing-custom-steps](03-Writing-custom-steps).

### Query
If you're running the iOS5 iPhone simulator run `irb_ios5.sh` otherwise: `irb_ios4.sh`.
(if you're running iPad edit the appropriate script and change `iphone` to `ipad`).

Notice that the sample app has a button: "Login".
Now try this from the irb:

    ruby-1.9.2-p290 :003 > query("button")

You should see something like this:

    => ["<UIRoundedRectButton: 0x6567e00; frame = (109 215; 73 37); opaque = NO; autoresize = RM+BM; layer = <CALayer: 0x6567ef0>>"]

The `query` function takes a string query as an argument. They query argument is similar to a css selector, for example we can do:

    ruby-1.9.2-p290 :009 > query("button label")
     => ["<UIButtonLabel: 0x6624f40; frame = (16 9; 40 19); text = 'Login'; clipsToBounds = YES; opaque = NO; userInteractionEnabled = NO; layer = <CALayer: 0x6645ec0>>"]

It may also take parameters that are mapped to Objective-C selectors on the found object.

    ruby-1.9.2-p290 :010 > query("button label", :text)
    => ["Login"]

The full syntax for query is beyond the scope of the Getting started guide.
It is documented in the wiki at [Query syntax](05-Query-syntax).

### Touch

Anything that can be found using query can also be touched.
Try this while you watch the iOS Simulator:

    ruby-1.9.2-p290 :011 > touch("button")

Notice that the button is touched (turns blue), although this button doesn't do anything.

You can also touch the tab bars:

    ruby-1.9.2-p290 :016 > touch("tabBarButton index:1")

The filter: `index:1` means that it is the second tab-bar button that should be touched.

### Setting accessibility labels

In general UI views are found using accesibility labels. To use those in the simulator they must be enabled.

* Press the "home-screen" button in the iOS Simulator
* Scroll left and open the Settings app inside iOS Simulator
* Select `General` > `Accessibility` > `Accessibility Inspector` : On.
* Re-run the sample app from XCode.

In your irb session try this:

    ruby-1.9.2-p290 :025 > query("view marked:'switch'")

This command finds a view with accessibility label 'switch' (not that we use single quotes to delimit the accessibility label.

In general, many views automatically have accessibility labels that "make sense". For example the tab bar buttons have accessibility labels:

    ruby-1.9.2-p290 :029 > touch("tabBarButton marked:'second'")

To explicitly control accessibility labels on your views use:
`isAccessibilityElement = YES, and accessibilityLabel = @"somelbl";` This can be done in interface builder or programmatically:

        (void) viewDidLoad {
            [super viewDidLoad];
            self.uiswitch.isAccessibilityElement = YES;
            self.uiswitch.accessibilityLabel = @"switch";
        }

## Next steps

Surprisingly, these commands are enough to navigate fairly many iOS apps. However, there are many more commands available. You can start testing your app using the [Predefined steps](02-Predefined-steps). Or you can jump into writing  [Custom steps](03-Writing-custom-steps).