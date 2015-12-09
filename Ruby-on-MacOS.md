## Ruby Versions

```
recommended => ruby 2.2   # or the most recent version
    minimum => ruby 2.0
```

Both Yosemite (10.10) and El Capitan (10.11) ship with ruby 2.0 pre-installed.  We recommend you install and use a _ruby manager_ on MacOS for several reasons:

* Apple's version is always several steps behind the most recent version,
* by default, Apple's version requires `sudo` to install gems,
* the ruby version on your local machine should match the ruby version in CI, including the ruby version on the Xamarin Test Cloud,
* everyone on your team should be using the same ruby version.

**You should never install a gem with sudo.**

Using `sudo` is inherently dangerous.  Executing a `gem install` with `sudo` is even more dangerous because gems can execute code at install time.  This means they could erase parts of your hard drive or publish sensitive information to the internet.  Installing gems with `sudo` on MacOS can overwrite the pre-installed system gems which could cause internal MacOS and Xcode tools to fail.

* https://github.com/wmorgan/killergem
* https://twitter.com/timcharper/status/26202857990

Still not convinced?  See what others have to say:

* https://robots.thoughtbot.com/psa-do-not-use-system-ruby
* http://stackoverflow.com/questions/2119064/sudo-gem-install-or-gem-install-and-gem-locations

## calabash-sandbox

If you are getting started with ruby and Calabash, we recommend the `calabash-sandbox`; it will get you up and running with Calabash in minutes.

* [calabash/install/README.md](https://github.com/calabash/install)

## Ruby managers on MacOS

The Calabash team at Xamarin uses both rbenv and rvm.

### rbenv

rbenv is a system for managing ruby versions.

* [github project](https://github.com/sstephenson/rbenv)
* [installing with ruby-build](https://github.com/sstephenson/ruby-build)

You can also install rbenv with [homebrew](https://github.com/sstephenson/rbenv#homebrew-on-mac-os-x).

### rvm

[rvm](https://rvm.io/) is another ruby management system.

_There are many users who use rvm with success, but we have had some users report problems using rvm + Calabash iOS._

## Tip - gems installing slowly?

```
$ gem source -r http://gems.rubyonrails.org
http://gems.rubyonrails.org removed from sources
```

Avoid installing documentation:

```
# Create a ~/.gemrc with the following:
install: --no-document --env-shebang
update:  --no-document --env-shebang
```

## Tip - Use bundler

http://bundler.io/

> Bundler maintains a consistent environment for ruby applications. It tracks an application's code and the rubygems it needs to run, so that an application will always have the exact gems (and versions) that it needs to run. 

We recommend that you _always_ use a Gemfile and bundler.