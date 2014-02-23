## Ruby Versions

```
recommended => ruby 2.0
    minimum => ruby 1.8.7
```

_We plan on dropping ruby 1.8.7 support in the near future (as of Q1 of 2014)._

### MacOS 10.9 Mavericks

Mavericks ships with ruby 2.0 pre-installed.  

### MacOS 10.8 and 10.7

These versions of MacOS ship with ruby 1.8.7 pre-installed.

## ruby managers on MacOS

If you want to upgrade your ruby version there are a couple of alternatives.

### rbenv

rbenv is a system for managing ruby versions.

* [github project](https://github.com/sstephenson/rbenv)
* [installing with ruby-build](https://github.com/sstephenson/ruby-build)

You can also install rbenv with [homebrew](https://github.com/sstephenson/rbenv#homebrew-on-mac-os-x).

### rvm

[rvm](https://rvm.io/) is another ruby management system.

_There are many users who use rvm with success, but we have had some users report problems using rvm + calabash-ios._

### Calabash.app - EXPERIMENTAL 

The Calabash.app offers a sandbox ruby 2.0 environment with calabash-ios and calabash-android pre-installed.

* https://s3.amazonaws.com/calabashapp/Calabash.zip

## Tip - gems and sudo 

If you are using ruby manager (rbenv or rvm), you should _not_ install gems with `sudo`.

## Tip - gems installing slowly?

This tip might help you.

```
$ gem source -r http://gems.rubyonrails.org
http://gems.rubyonrails.org removed from sources
```

## Tip - use bundler

http://bundler.io/

> Bundler maintains a consistent environment for ruby applications. It tracks an application's code and the rubygems it needs to run, so that an application will always have the exact gems (and versions) that it needs to run. 