## Introduction

This document details how to build the AppScale Tools on Mac OSX 10.8 (Mountain Lion). If you run into any problems, you can get help via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join #appscale on freenode.

## Step 1: Install homebrew

Install [homebrew](http://mxcl.github.com/homebrew/) first.

Make sure that homebrew is installed properly with `brew doctor`. Fix all issues if there are any.

## Step 2: Get appscale-tools

Get latest appscale tools. If a newer version is available at the [appscale download page](http://download.appscale.com), please update this page accordingly.

```
brew install wget
brew install ssh-copy-id
brew install swig
wget https://github.com/AppScale/appscale-tools/archive/1.13.0.tar.gz -O appscale-tools-1.13.0.tar.gz
tar xvf appscale-tools-1.13.0.tar.gz

sudo ./appscale-tools-1.13.0/osx/appscale_install.sh
```

Create/edit your `~/.profile` file and add
```
export PATH="$PATH:/usr/local/share/python:/usr/local/appscale-tools/bin"
```

Read in the exported path variable
```
. ~/.profile
```

Test your setup by running `euca-version`. It should print `euca2ools 2.1.1 (Stencil)`

And you're good to go!