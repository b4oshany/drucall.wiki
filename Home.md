# Welcome to the drucall wiki!

DruCall is the WebRTC calling module for Drupal.

# Installation Guide

### Easy install for Drucall on Debian/Ubuntu/Mint

The dependency manager on a Debian or Ubuntu Linux system can automatically install the web server, Drupal itself, all the dependencies, third-party JavaScript and the DruCall module. After setting up the server, just run the following commands:

```Bash
# apt-get update
# apt-get install drupal7-mod-drucall
```

### Manual Installation

Read http://cgit.drupalcode.org/drucall/tree/README.txt or this module [Read Me](https://github.com/b4oshany/drucall).


# Configuration

Go to the Administration / Configuration / DruCall / Settings panel, http://your-drupal-site/admin/config/drucall/settings and enter the required config data. Here is an example of the configuration js file: [config.js]  (NB. All configuration data in the [config.js] file is derived from the Drucall settings page).

# Available SIP servers
https://rtc.debian.org/
https://freephonebox.net/
http://www.sip5060.net/test-calls

# Examples of Drupal Drucall

http://www.lumicall.org/drucall

# Additional Notes
eg. http://rtcquickstart.org/guide/multi/index.html

# Advice from Mentor
http://debrtc.org
  - this is a lab server that was used by the student creating
rtc.debian.org  last year

You can use any value you like for the "Display name"

There are accounts that you can use as the "SIP address"

  test1@debrtc.org
  test2@debrtc.org
  ...
  test9@debrtc.org

Password for all the accounts is abc

You should try logging in from two computers (or two people logging in)
as test1@debrtc.org and test2@debrtc.org and calling each other

Then leave the test1 user logged in using debrtc.org and put the test2
user credentials into your DruCall module configuration page.

You can find the rest of the settings for the DruCall configuration in
http://debrtc.org/config.js

Once you do that, you should be able to make a call from the test2 user
(in DruCall) to the test1 user

If you have any trouble, have a look at the JavaScript console and feel
free to ask questions.

[config.js]: http://debrtc.org/config.js