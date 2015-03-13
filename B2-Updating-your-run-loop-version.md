Run-loop is the bridge between Calabash iOS and the instruments command-line tool.   It also handles many of the iOS Simulator interactions.

### Use bundler

What is bundler?

> Bundler provides a consistent environment for Ruby projects by tracking and installing the exact gems and versions that are needed. [1]

##### Example Gemfile

```
source 'https://rubygems.org'
gem 'run_loop', '~> 1.0.8'
gem 'calabash-cucumber', '~> 0.10.1'
```

##### Update the Gemfile.lock to use the latest run-loop version

```
$ bundle update
```

### Without bundler

Not using bundler and Gemfile?

```
$ gem update --system
$ gem uninstall -Vax --force --no-abort-on-dependent run_loop
$ gem install run_loop
```

### Still installing gems with sudo?

Have a look at the Xamarin docs for a better way. [2]

Or use a ruby manager like rbenv [3] or rvm [4].

The Calabash iOS and Android devs use rbenv, rvm, and the method described in the Xamarin docs.

The Calabash iOS toolchain is tested with rvm in Travis CI and with rbenv in Jenkins.

- [1] http://bundler.io/
- [2] http://developer.xamarin.com/guides/testcloud/calabash/osx-installation/
- [3] https://github.com/sstephenson/rbenv
- [4] http://rvm.io/

#### Why you should not use `sudo` to install gems.

Using `sudo` is inherently dangerous.  Executing a `gem install` with sudo is even more dangerous because gems can execute code at install time.

* https://github.com/wmorgan/killergem
* https://twitter.com/timcharper/status/26202857990

Still not convinced?  https://robots.thoughtbot.com/psa-do-not-use-system-ruby