The main functionality this player provides is the capability to add or remove extensions (plugins) that can change significantly the user interface and the functionalities.

## What is a plugin?
A plugin is a simple dynamic library that the application loads at runtime extending the software's functionalities.
To do that you need to code a QT plugin.

For more informations about QT plugins you should take a look at this pages:
- [General explanation](http://doc.qt.io/qt-5/plugins-howto.html)
- [Example of a simple plugin](http://doc.qt.io/qt-5/qtwidgets-tools-echoplugin-example.html)

## How?
Coding a plugin for this player requires that the C++ interface (that will be used by the QT plugin) is a `IPlugin`.
All the functionality exposed by your plugin must be added as **Features**.

### Features
![main](https://user-images.githubusercontent.com/17594867/40487817-9b012170-5f65-11e8-882e-b2243bb2e1a8.png)