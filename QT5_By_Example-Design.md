This application has grown from a small bit of code to something bigger.  You can use this code as
part of What We Know about QT, but that is mostly intended for the code in the tabs.

However you may want to know a bit about what is done in the code that supports the tabs.

The main application is in [[https://github.com/russ-hensel/qt5_by_example/blob/main/qt5_by_example.py]] which
sets up an application and its main window]]  and of course it calls on other modules and objects
to build the rest of the applications.

The tabs are tracked and built by scanning directories for files/modules that hold tabs. 
They are then entered into a sqlite db which is then hooked up to to the user interface.

Each tab is created from a base tab qt5_by_example/tab_base.py at main · russ-hensel/qt5_by_example
[[https://github.com/russ-hensel/qt5_by_example/blob/main/tab_base.py]] which has some of the
infrastructure to support the example tabs.  

For the sql widgets there is a second sqlite db.
