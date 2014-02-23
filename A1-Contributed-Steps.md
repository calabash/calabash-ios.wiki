## Contributed Steps

Do you have step that you think the community should know about?

Add it here!

###### deprecated contributions

A big thanks goes out to previous contributions that no longer work because of changes in the ruby API and/or changes to UIKit

* Bruno Scheele's Keyboard step

## TableView actions

##### contributed by [Moncef Belyamani](http://www.moncefbelyamani.com)
* [Swipe to delete all cells in a Table View](http://www.moncefbelyamani.com/a-calabash-custom-step-to-swipe-to-delete-all-cells-in-a-table-view/) - **contains references to outdated UIKit elements**

## Buttons

##### contributed by Brad Taylor

    Then /^I should see "([^\"]*)" (un)?checked$/ do |label, un|
      sel = query("button marked:'#{label}'", :isSelected)[0]
      if un.nil?
        screenshot_and_raise "Expected check button checked" if sel == '0'
      else
        screenshot_and_raise "Expected check button unchecked" if sel == '1'
      end
    end

## Views

##### contributed by [Jens Kohl](https://github.com/jk)

> Personally I use this step a lot while prototyping my scenarios. But consider writing a more specific step definition, when you've grown a feeling for what your scenarios should look like.

    Then /^I (?:press|touch) (?:the) (\d+)(?:st|nd|rd|th) "([^\"]+)" view$/ do |index, class_name|
      touch("view:'#{class_name}' index:#{index}")
      sleep(STEP_PAUSE)
    end

## Date Pickers

***Update*** calabash-ios supports interactions with UIDatePickers

`picker_set_date_time`

Google Group Discussions - thanks to everyone who is participating in these on-going discussions.

* [Scroll picker wheel](https://groups.google.com/d/topic/calabash-ios/Phmle5i2JvA/discussion)
* [Problems with Picker](https://groups.google.com/d/msg/calabash-ios/BVZepgX02hk/KpcViF1SK8EJ)
* [Date picker issue](https://groups.google.com/d/msg/calabash-ios/s1Z6se1uMY4/0hOHZHy9GIsJ)

## Sliders

***Update*** calabash-ios supports interactions with UISliders

This is not part of the official API. See [this pull request](https://github.com/calabash/calabash-ios/pull/227) for details

`map(query_str, :changeSlider, value_str, *args)`

## Other

##### Facebook safari login - contributed by Satoridigital

* [https://gist.github.com/3742748](https://gist.github.com/3742748)

##### briar - extends calabash-ios and provides tools to improve your workflow

* https://github.com/jmoody/briar