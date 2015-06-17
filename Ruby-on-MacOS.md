## Ruby Versions

```
recommended => ruby 2.2   # or the most recent version
    minimum => ruby 1.9
```

_We plan on dropping ruby 1.9 support in the near future (as of Q2 of 2015)._

### MacOS 10.9 and 10.10

Both Yosemite and Mavericks ship with ruby 2.0 pre-installed.  We recommend you install and use a ruby manager on MacOS because Apple's version is always several steps behind the most recent version.  More importantly, by default, Apple's version requires `sudo` to install gems.

**You should never install a gem with sudo.**

During installation, a gem can execute arbitrary commands.  This means a gem installed with `sudo` could wipe your entire hard drive, upload private data to a server, or install malware on your machine.

Here are some examples of malicious gems.  **Don't try these!**

* https://github.com/wmorgan/killergem
* https://twitter.com/timcharper/status/26202857990

Still not convinced that MacOS system ruby is a bad idea? 

* https://robots.thoughtbot.com/psa-do-not-use-system-ruby

If you must use Calabash with Apple's system ruby, please follow these excellent instructions to configure your ruby environment.

* http://developer.xamarin.com/guides/testcloud/calabash/configuring/osx/

## Ruby managers on MacOS

The Calabash team at Xamarin uses both .rbenv and .rvm.  We prefer .rbenv because rvm users have reported issues installing the Calabash toolchain.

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