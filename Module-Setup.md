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

* [Font Awesome]()
* [JSCommunicator]()
* [ArbiterJS]()
* [JsSIP]()
* [jQuery-i18n-properties]()

Create a library for each of the modules, relative to the Drupal home, i.e.
```Bash
 sites/all/libraries/<module_name>
```
The module name should not contain in `.` (dots) or spaces. In addition, it should be lowercase.

The libraries folder should look like the following:

![Libraries Folder](http://osoobe.tk/imgs/libraries.png)

or

https://github.com/b4oshany/DrupalCall/tree/master/sites/all/libraries
