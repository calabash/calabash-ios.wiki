You can change the Language and Locale settings by telling Calabash to launch the app with arguments.

The following Before hook will launch the app with Spanish as the primary language. Thanks @yakovsh 

```
module Calabash::Launcher
  @@launcher = nil

  def self.launcher
    @@launcher ||= Calabash::Cucumber::Launcher.new
  end

  def self.launcher=(launcher)
    @@launcher = launcher
  end
end

Before do |scenario|
  launcher = Calabash::Launcher.launcher
  options = {
    :args => ["-AppleLanguages", "(es)"]
  }

  launcher.relaunch(options)
  launcher.calabash_notify(self)
end
```

This NSHipster page has examples of other launch arguments:

* http://nshipster.com/launch-arguments-and-environment-variables/
