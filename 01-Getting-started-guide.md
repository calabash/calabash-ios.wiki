This guide gives an introduction to writing and running tests with Calabash iOS.
You must first have successfully completed the installation guide at

[https://github.com/calabash/calabash-ios](https://github.com/calabash/calabash-ios)

Familiarity with the [Cucumber tool](http://cukes.info) is helpful, 
but shouldn't be absolutely necessary.

Exploring the your app (or the sample project).
-----------------------------------------------

From Xcode, start your app with the -cal scheme in iOS simulator.  Alternatively if you
want to start with the sample app, make sure you clone the git repository

[calabash/calabash-ios-example](https://github.com/calabash/calabash-ios-example)
 
and follow the installation instructions (fast track) at [https://github.com/calabash/calabash-ios](https://github.com/calabash/calabash-ios).

### Run it
In Xcode, select the -cal scheme and do CMD-R to run. 
Look at the log output and verify that you see:

    LPSimpleExample[11298:13703] HTTPServer: Started HTTP server on port 37265

If that message is there, you're good to go.

### Setup testing.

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
(default is OS=ios5 and DEVICE=iphone so you don't actually have to say that).

    krukow:~/tmp/sample$ OS=ios5 cucumber 
    ...
    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly
    
      Scenario: Example steps 
        Given I am on the Welcome Screen                 # features/step_definitions/my_first_steps.rb:1
        Then I swipe left                                # calabash-cucumber-0.9.74/features/step_definitions/calabash_steps.rb:179
        And I wait until I don't see "Please swipe left" # calabash-cucumber-0.9.74/features/step_definitions/calabash_steps.rb:117
        And take picture                                 # calabash-cucumber-0.9.74/features/step_definitions/calabash_steps.rb:174
      Saved screenshot: screenshot_10.png

If everything went well it should have started the iOS simulator with your app, run the sample test and taken a screenshot (saved as screenshot_10.png). Obviously we'd want to do more than just screenshotting.
We'll get to that next!

If something went wrong it is most likely because your XCode is building your app in a non-expected location. The default location is `~/Library/Developer/Xcode/DerivedData/??-xyz/Build/Products/Debug-iphonesimulator/??-cal.app`. Where ?? is your app name and xyz is a random set of characters. If you are building to another location you need to open the file `features/support/launch.rb` and comment-in `APP_BUNDLE_PATH` and set it the path where Xcode placed your built .app folder. (Alternatively specify the environment variable APP_BUNDLE_PATH).

## Using the predefined steps

Take a look at the file `features/my_first.feature`:

    krukow:~/tmp/sample$ cat features/my_first.feature 
    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly
    
    Scenario: Example steps
      Given I am on the Welcome Screen
      Then I swipe left
      And I wait until I don't see "Please swipe left"
      And take picture

This feature has a single scenario (Example steps) which should correspond to a use case. It probably doesn't make any sense for your application or the sample app. But you can try one of the predefined steps to touch a view on screen. In the sample app, let's try and touch the tab bar button `Second` using the predefined step `I touch "..."`:

    Feature: Running a test
      As an iOS developer
      I want to have a sample feature file
      So I can begin testing quickly
    
    Scenario: Example steps
      Given I am on the Welcome Screen
      And I touch "Second"

and run

    krukow:~/tmp/sample$ cucumber
    ...
    Given I am on the Welcome Screen # features/step_definitions/my_first_steps.rb:1
    And I touch "Second"             # calabash-cucumber-0.9.74/features/step_definitions/calabash_steps.rb:15
    
    1 scenario (1 passed)
    2 steps (2 passed)
    0m4.585s

You can continue in this fashion using the predefined steps defined in Calabash.
They are documented here:

[Predefined steps](02-Predefined-steps)

Soon you'll want to define your own steps. This is documented in detail here:

[Writing custom steps](03-Writing-custom-steps)

But before you do that. Please read:

## Explore interactively!

A nice way to use calabash is to explore it interactively. To start-up a console, you can run the command: `calabash-ios console` (which is a wrapper for the scripts: `irb_ios4.sh` or
`irb_ios5.sh` which was copied when you ran `calabash gen`).

Try starting your app using the -cal scheme from Xcode and then run `calabash-ios console`.
This will give you a Calabash console (it is just a Ruby irb with calabash loaded).

From this console you can explore your application interactively.

You can query, touch, scroll, etc from the irb session. You'll see how below.
By the way. This information below also serves as an introduction for the APIs that are available when writing custom steps as described in [03-Writing-custom-steps](03-Writing-custom-steps).

### Query
Notice that the sample app has two buttons. Now try this from the console:

    irb(main):001:0> query("button")

You should see something like this:

    => [{"class"=>"UIRoundedRectButton", "frame"=>{"y"=>287, "width"=>72, "x"=>100, "height"=>37}, "UIType"=>"UIControl", "description"=>"<UIRoundedRectButton: 0x7d463d0; frame = (100 287; 72 37); opaque = NO; autoresize = RM+BM; layer = <CALayer: 0x7d46ae0>>"}, {"class"=>"UIRoundedRectButton", "frame"=>{"y"=>215, "width"=>73, "x"=>109, "height"=>37}, "UIType"=>"UIControl", "description"=>"<UIRoundedRectButton: 0x7d3a760; frame = (109 215; 73 37); opaque = NO; autoresize = RM+BM; layer = <CALayer: 0x7d3a8a0>>"}]

This is actually an array with two objects that are descriptions of the two buttons. For example, the class of the first button is "UIRoundedRectButton". We can dive into this information using Ruby programming:

    irb(main):006:0> result = query("button")
    ...
    irb(main):007:0> btn1 = result[0]
    ...
    irb(main):008:0> class1 = btn1["class"]
    => "UIRoundedRectButton"

The `query` function takes a string query as an argument. They query argument is similar to a css selector, for example we can do:

    irb(main):012:0> query("button index:0 label")
    => [{"class"=>"UIButtonLabel", "frame"=>{"y"=>9, "width"=>38, "x"=>17, "height"=>19}, "UIType"=>"UIView", "description"=>"<UIButtonLabel: 0x7d41120; frame = (17 9; 38 19); text = 'other'; clipsToBounds = YES; opaque = NO; userInteractionEnabled = NO; layer = <CALayer: 0x7d40510>>"}]

This means "find the first button, and then inside of that find all labels".

Query may also take parameters that are mapped to Objective-C selectors on the found object.

    irb(main):014:0> query("button index:0 label", :text)
    => ["other"]

Query is very powerful, but the full syntax and power of query is beyond the scope of the Getting started guide. It is documented in the wiki at [Query syntax](05-Query-syntax).

### Touch

Anything that can be found using query can also be touched.
Try this while you watch the iOS Simulator:

    irb(main):017:0>  touch("button index:0")

Notice that the button is touched (turns blue), although this button doesn't do anything.

You can also touch the tab bars:

    rb(main):08:0>  touch("tabBarButton index:1")

The filter: `index:1` means that it is the second tab-bar button that should be touched.

### Setting accessibility ids and labels

In general UI views are found using accessibility ids or labels. Go to the "First" tab in simulator, and then in your console session try this:

    irb(main):020:0> query("view marked:'switch'")
    => [{"class"=>"UISwitch", "frame"=>{"y"=>148, "width"=>79, "x"=>106, "height"=>27}, "UIType"=>"UIControl", "description"=>"<UISwitch: 0x7d3ffb0; frame = (106 148; 79 27); opaque = NO; autoresize = RM+BM; layer = <CALayer: 0x7d40050>>"}]

This command finds a view with accessibility id or label 'switch' (not that we use single quotes to delimit the accessibility label.

In general, many views automatically have accessibility labels that "make sense". For example the tab bar buttons have accessibility labels:

    irb(main):021:0> touch("tabBarButton marked:'Second'")
    => ["<UITabBarButton: 0x7d34fa0; frame = (82 1; 76 48); opaque = NO; layer = <CALayer: 0x7d37900>>"]

To explicitly control accessibility labels on your views use:
`isAccessibilityElement = YES, and accessibilityLabel = @"somelbl";` This can be done in interface builder or programmatically:

        (void) viewDidLoad {
            [super viewDidLoad];
            self.uiswitch.isAccessibilityElement = YES;
            self.uiswitch.accessibilityLabel = @"switch";
        }

## A Note about Ids

On iOS5+, the recommended approach is to use `accessibilityIdentifier`. This is preferred because accessibility labels should be localized.

See [http://developer.apple.com/library/ios/#documentation/uikit/reference/UIAccessibilityIdentification_Protocol/Introduction/Introduction.html](http://developer.apple.com/library/ios/#documentation/uikit/reference/UIAccessibilityIdentification_Protocol/Introduction/Introduction.html)


## Next steps

Surprisingly, these commands are enough to navigate fairly many iOS apps. However, there are many more commands available. You can start testing your app using the [Predefined steps](02-Predefined-steps). Or you can jump into writing  [Custom steps](03-Writing-custom-steps).