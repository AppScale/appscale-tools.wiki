## Introduction

This document details how to build the AppScale Tools on Mac OSX 10.8 (Mountain Lion). If you run into any problems, you can possibly get help via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join #appscale on freenode.

## Step 1: Install homebrew

Install [homebrew](http://mxcl.github.com/homebrew/) first.

Make sure that homebrew is installed properly with `brew doctor`. Fix all issues if there are any.

## Step 2: Get appscale-tools

Get latest appscale tools (1.6.7 at time of writing). If a newer version is available at the [appscale download page](http://download.appscale.com), please update this page accordingly.

```
brew install wget
wget https://github.com/AppScale/appscale-tools/archive/1.6.7.tar.gz -O appscale-tools-1.6.7.tar.gz
tar xvf appscale-tools-1.6.7.tar.gz

./appscale-tools-1.6.7/osx/appscale_install.sh
```

Create/edit your `~/.profile` file and add
```
export PATH="$PATH:/usr/local/share/python:/usr/local/appscale-tools/bin"
```

Read in the exported path variable
```
. ~/.profile
```

Test your setup by running `euca-version`. Is should print `euca2ools 2.1.0 (Stencil)`

And you're good to go!