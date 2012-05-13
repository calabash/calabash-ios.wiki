This page contains different tips and info that may be relevant to building better tests with Calabash iOS.

Handling quotes
=====================

The [query language](https://github.com/calabash/calabash-ios/wiki/05-Query-syntax) that Calabash uses single quotes `'` to delimit strings. This has an unfortunate interaction with the Ruby API.

What this means is that strings that contain single quotes must be escaped in a special way. With Calabash-iOS 0.9.53 this is partially remedied.

1) A new function `escape_quotes` is introduced in operations.rb. To use, call `escape_quotes` on a string containing quotes like `"Karl's"`. This gives a new string that you can pass to `query` and the other operations.

2) The previous difference between touch and query in handling of quotes should disappear.

Example:

    irb(main):001:0> txt = "karl's"
    => "karl's"
    
    irb(main):002:0> txt = escape_quotes("karl's")
    => "karl\\'s"
    
    irb(main):003:0> query("view marked:'#{txt}'")
    => ["<UIRoundedRectButton: 0x7e95840; frame = (100 287; 72 37); opaque = NO; autoresize = RM+BM; layer = <CALayer: 0x7e95700>>"]
    
    irb(main):004:0> touch("view marked:'#{txt}'")
    => ["<UIRoundedRectButton: 0x7e95840; frame = (100 287; 72 37); opaque = NO; autoresize = RM+BM; layer <CALayer: 0x7e95700>>"]


More..
=====================