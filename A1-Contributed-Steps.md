User contributed custom steps.

##TableView actions
[Moncef Belyamani](http://www.moncefbelyamani.com):

[Swipe to delete all cells in a Table View](http://www.moncefbelyamani.com/a-calabash-custom-step-to-swipe-to-delete-all-cells-in-a-table-view/)

##Keyboard
Bruno Scheele

    require 'calabash-cucumber/calabash_steps'

    Then /^I should see the keyboard$/ do
        res = element_exists( "keyboardAutomatic" )
        if not res
            screenshot_and_raise "Expected keyboard to be visible."
        end
    end

    Then /^I should not see the keyboard$/ do
        res = element_exists( "keyboardAutomatic" )
        if res
            screenshot_and_raise "Expected keyboard to not be visible."
        end
    end

##Buttons
Brad Taylor

    Then /^I should see "([^\"]*)" (un)?checked$/ do |label, un|
      sel = query("button marked:'#{label}'", :isSelected)[0]
      if un.nil?
        screenshot_and_raise "Expected check button checked" if sel == '0'
      else
        screenshot_and_raise "Expected check button unchecked" if sel == '1'
      end
    end

##Views
[Jens Kohl](https://github.com/jk): _Personally I use this step a lot while prototyping my scenarios. But consider writing a more specific step definition, when you've grown a feeling for what your scenarios should look like._

    Then /^I (?:press|touch) (?:the) (\d+)(?:st|nd|rd|th) "([^\"]+)" view$/ do |index, class_name|
      touch("view:'#{class_name}' index:#{index}")
      sleep(STEP_PAUSE)
    end

##Date Pickers

Google Group Discussions - thanks to everyone who is participating in these on-going discussions.

* [Scroll picker wheel](https://groups.google.com/d/topic/calabash-ios/Phmle5i2JvA/discussion)
* [Problems with Picker](https://groups.google.com/d/msg/calabash-ios/BVZepgX02hk/KpcViF1SK8EJ)
* [Date picker issue](https://groups.google.com/d/msg/calabash-ios/s1Z6se1uMY4/0hOHZHy9GIsJ)

[briar gem: lib/briar/picker](https://github.com/jmoody/briar/tree/master/lib/briar/picker) - a work in progress

##Sliders

[briar gem: lib/briar/control/slider.rb](https://github.com/jmoody/briar/blob/master/lib/briar/control/slider.rb) - a work in progress

#Facebook safari login
[https://gist.github.com/3742748](https://gist.github.com/3742748)