**DEPRECATED API**

Apple dropped support for the record/playback APIs on iOS > 6.

# Playback
### `playback(recording, options={})`

Plays a pre-recorded sequence of events on your app. The recording is described in greater detail in the document: [Touch recording and playback](04-Touch-recording-and-playback). Playback is very powerful and the basis of all touch synthesis in Calabash iOS. 

The argument `recording` must be the name of a previously recorded sequence (or one of the pre-defined by Calabash like "touch").

The options hash can contain two keys: `"query"` and `"offset"`. The optional "query" key must be a uiquery to identify which view to playback the recorded touch-events on. If "query" is left out the *exact same* touch events that were recorded are played back. The "offset" key is an optional offset from the centre of the "query" view. For example:

    irb(main):103:0> playback "drag_switch_around", :query => "view marked:'switch'", :offset => {:x=>2, :y=>0}

### `record_begin` and `record_end`
Records a sequence of events and saves them to disk. The functions are always used together. You start a recording by calling `record_begin`. You then perform the events to record on device or simulator. When done you call `record_end("my_recording")` to save the events to disk. Example:

    irb(main):104:0> record_begin
    => ""
    irb(main):105:0> record_end "move_down"
    => "move_down_ios5_iphone.base64"

You can playback "move_down" using the `playback` function. A file by name "move_down_ios5_iphone.base64" containing the touch events is saved to disk. The preferred location for these files is the `features` folder.

*Notes* There is a change in representation of touch events between iOS4 and iOS5. This is the reason for the environment variable `OS=ios5` or `OS=ios4`. If you need to support iOS4 you need to do separate recordings for iOS4 and iOS5. It is also recommended that you do separate recordings for iPhone and iPad. This is the reason for the environment variable `DEVICE=iphone` or `DEVICE=ipad`
