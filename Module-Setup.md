# Required Modules

* [Libraries](https://www.drupal.org/project/libraries)
* [JsSIP](https://www.drupal.org/project/jssip)
* [jQuery-i18n-properties](https://www.drupal.org/project/jqueryi18nproperties)
* [ArbiterJS](https://www.drupal.org/project/arbiterjs)
* [Font Awesome](https://www.drupal.org/project/fontawesome)
* [JSCommunicator](https://www.drupal.org/project/jscommunicator)
* [DruCall Phone](https://www.drupal.org/project/drucall)

# Setup Project

Once you've installed the required modules you need to download the static files for the following modules:

* [Font Awesome](http://fortawesome.github.io/Font-Awesome/)
* [JSCommunicator](https://github.com/opentelecoms-org/jscommunicator/blob/master/JSCommUI.js)
* [ArbiterJS](http://arbiterjs.com/)
* [JsSIP](http://jssip.net/)
* [jQuery-i18n-properties](https://github.com/jquery-i18n-properties/jquery-i18n-properties/blob/master/jquery.i18n.properties.js)

Create a library for each of the modules, relative to the Drupal home, i.e.
```Bash
 sites/all/libraries/<module_name>
```
The module name should not contain in `.` (dots) or spaces. In addition, it should be lowercase.

The libraries folder should look like the following:

![Libraries Folder](http://osoobe.tk/imgs/libraries.png)

or

https://github.com/b4oshany/DrupalCall/tree/master/sites/all/libraries

***NOTE*** Each module suppose to have a VERSION file in its static folder. Create a VERSION file and add the version number to it, e.g.
***fontawsome/VERSION***
```
4.3.0
```

Here is an example of a basic setup:
https://github.com/opentelecoms-org/drupal-mod-arbiterjs