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

and you have TarnaBot added to your project. Now add it as a library to App. Right click on App in the left pane and 
choose "Add library", then choose "Internal library" and you should find tarnabot listed. DO NOT FORGET to add "/include" to the include path.

Qt Creator automatically opens App's .pro file after adding the library. The last step is to add the network module to our app. At the beginning of the .pro file, add
    QT += network
and we are done.

### See also