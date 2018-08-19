TarnaBot is a standard library, purely written in Qt. You can use any method of your choice to add it to a project but for the beginners, a simple method is explained below.

# Create the project
Create a "Subdirs project" using Qt Creator, give it a name like "MyFirstBot", and then you are asked to add a subproject. Choose whatever you want (it can even be a Qt Quick app) and give it a name like "App".

# Add the library
Clone or submodule the library into a directory named lib inside your project's root directory. Your project's structure should look like this:

    .
    |__ App
    |   |__ main.cpp
    |   |__ App.pro
    |__ lib
    |   |__ TarnaBot
    |       |__ TarnaBot.pro
    |__ MyFirstBot.pro

Then go to MyFirstBot.pro and edit it as follows:

    TEMPLATE = subdirs
    SUBDIRS += \
        TarnaBot \
        App
    
    TarnaBot.subdir = lib/TarnaBot
    App.depends = TarnaBot
    CONFIG += ordered

and you have TarnaBot added to your project. Now add it as a library to App. Right click on App in the left pane and choose "Add library", then choose "Internal library" and you should find tarnabot listed. DO NOT FORGET to add "/include" to the include path.

Qt Creator automatically opens App's .pro file after adding the library. The last step is to add the network module to our app. At the beginning of the .pro file, add
    QT += network
and we are done.

# Creating a bot object
Now, all you should do is to start coding! You can create an instance of TarnaBot class or derive a class from it.
Then call the appropriate constructor to create an object. You can set the proxy and/or type of update fetching through the constructor.

# Update fetching
There are two methods of update fetching:
* Automatic
* Manual

Passing the parameter "interval" to the constructor makes it automatic. Be sure to pass a positive (> 0) value, this value determines the update fetching interval in milliseconds. To do it manually don't pass or pass a negative or zero value as an interval. In both methods, the getUpdate method will return an instance of Update (useful for manual fetching) and emits an "updateReceived" signal which carries an "Update" instance and can be connected and processed.

### See also
[Using a proxy](https://github.com/Codenegaar/TarnaBot/wiki/Using-a-proxy)