While MacOS comes with Ruby 1.8 preinstalled my preferred way of running Ruby is via the [rbenv](https://github.com/sstephenson/rbenv) project which is a neat way of managing several installations af ruby at the same time. There is a nice plugin for rbenv called [ruby-build](https://github.com/sstephenson/ruby-build) which make installing new Ruby versions very easy.

To install and use a newer version of Ruby, e.g., version 1.9.3-p194 which I'm currently using do the following:

1. Install rbenv as described here: [https://github.com/sstephenson/rbenv#section_2](https://github.com/sstephenson/rbenv#section_2)

2. Install the ruby-build plugin as described here: [https://github.com/sstephenson/ruby-build](https://github.com/sstephenson/ruby-build)

Now run the following command:

    krukow:~$ rbenv install 1.9.3-p194
    Downloading http://pyyaml.org/download/libyaml/yaml-0.1.4.tar.gz...
    ...

To start using 1.9.3-p194 run

    krukow:~$ rbenv global 1.9.3-p194 
    krukow:~$ ruby -v
    ruby 1.9.3p194 (2012-04-20 revision 35410) [x86_64-darwin11.4.0]

and you're good to go!  (`rbenv install` shows you all supported versions)

#Really slow gem installs?
For some reason I had added a bad repo to my gem sources. Running:

    gem source -r http://gems.rubyonrails.org
    http://gems.rubyonrails.org removed from sources

Made it fast again!