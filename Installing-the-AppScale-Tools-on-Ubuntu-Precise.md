## Introduction

This document details how to build the AppScale Tools on an Ubuntu Precise 64-bit image. If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.

## Step 1: [[Download the AppScale Tools|http://www.appscale.com/community/downloads/]]

## Step 2: Run the Tools Build Script

Begin by becoming the root user and installing the AppScale Tools:

```
sudo su
unzip appscale-tools-2.1.0.zip
cd appscale-tools-2.1.0/debian
bash appscale_build.sh
```

You now have the AppScale Tools installed! Make sure to put the Tools in your PATH:

```
export PATH=$PATH:/usr/local/appscale-tools/bin
```

And you're good to go!