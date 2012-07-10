The Calabash iOS ruby API has a method `query` which takes as its first parameter a string which is a query that targets one or more view objects in the current screen in your app.

The syntax for queries is based on (but a reimplementation and extension of) [UIScript](http://code.google.com/p/uispec/wiki/Documentation#UIScript).

UIScript gives a nice "CSS-selector" like approach to finding view objects in your app screens.
Here are some examples from our [sample app](https://github.com/calabash/calabash-ios-example):

    krukow:~/tmp/sample$ ./irb_ios5.sh 
    irb(main):001:0> query "tabBarButton"
    => ["<UITabBarButton: 0x7c39fb0; frame = (2 1; 76 48); opaque = NO; layer = <CALayer: 0x7c39c10>>", "        <UITabBarButton: 0x7c3ca40; frame = (82 1; 76 48); opaque = NO; layer = <CALayer: 0x7c3bcf0>>", "<UITabBarButton: 0x7c39960; frame = (162 1; 76 48); opaque = NO; layer = <CALayer: 0x7c3d540>>", "<UITabBarButton: 0x7c3c690; frame = (242 1; 76 48); opaque = NO; layer = <CALayer: 0x7c3cfb0>>"]

As you can see this gives a description of the four tabBarButtons in our sample app.
However, often we are interested in the accessibility labels of the view objects (since the tests usually use those). The `query` command can actually take two arguments: a query and a selectors to run on the result:

    irb(main):003:0> query "tabBarButton", :accessibilityLabel
    => ["First", "Second", "Third", "Fourth"]

This is so commonly used (and acesibiliatyLabel is so hard to spell) that there is another command for this:

    irb(main):009:0> label "tabBarButton"
    => ["First", "Second", "Third", "Fourth"]

## Query syntax

Calabash iOS supports most of the query part of UIQuery which is documented [here](http://code.google.com/p/uispec/wiki/Documentation#UIQuery). 

## Traversal
In general a query is a sequence of class names in short form. For example,

     query "tableViewCell label"

this means find all the UILabel objects inside UITableViewCell objects accessible from the current view. As you can see a string like tableViewCell becomes UITableViewCell. 

Queries match on subclasses so if you have a custom table cell which inherits from UITableView cell then your custom object will be found by the query.

If you want to find a class that isn't prefixed by 'UI' then you can use the form 

    view:'full_classname' 

For example: 
    
    query("view:'MKMapView'")

Usually "tableViewCell label" means find a label *inside* a table view cell. But you can actually change the traversal direction. Here is an advanced example:

    label marked:'Tears in Heaven' parent tableViewCell descendant tableViewCellReorderControl

This query finds a label 'Tears in Heaven' and then proceeds to find the tableViewCell that contains this label (i.e., moving in the parent instead of descendant direction). From the tableViewCell we move down and find the tableViewCellReorderControl.

Valid directions are `descendant`, `parent` and `child`. Both `descendant` and `child` looks for subviews inside a view. The difference is that `descendant` keep searching down in the sub-view's subviews, whereas `child` only looks down one level.

## Filtering

You can also filter the results of a query. The simplest way is to used the special filter 'marked'. This filters by accessibility label:

    query "label marked:'Cell 8'"

This returns only the label with accessibilityLabel 'Cell 8'. 

Another way of filtering is using index

    query "label index:0"

which returns the first UILabel found. In general you can filter on any selector which returns a simple result like a number, string or BOOL.

     query "button isEnabled:1"

## Extensions and restrictions compared to UIScript

The query syntax doesn't support what UIScript calls View Interaction (which is touching etc on views).
The reason is that this is implemented elsewhere in Calabash and we found it useful to have the query part separated out.

Calabash supports some filters that are not present in UIScript. Particularly we support filtering by NSPredicates. For example searching for a string prefix:

    query "label {text LIKE 'Cell 1*'}"

which would return the labels with text Cell 1 and Cell 10.

In general you use a NSPredicate by writing a filter: `{selector OP comp}`, where selector is the name of a selector you want to perform on the object and OP and comp are an operation and something to compare with.

The full syntax for NSPredicate is documented at Apple: [NSPredicate](https://developer.apple.com/library/ios/#DOCUMENTATION/Cocoa/Reference/Foundation/Classes/NSPredicate_Class/Reference/NSPredicate.html)   

## WebView Support

Query can look into web views. This is described in a separate document:

[WebView Support](https://github.com/calabash/calabash-ios/wiki/06-WebView-Support)




 