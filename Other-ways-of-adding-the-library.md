In this article, you will learn alternative ways of adding/using TarnaBot.

# Internal library
It's the easiest approach, which we have preferred and explained in the article "Getting Started". In this method, you add the library's source code to be compiled and built beside your project.
## How to
Simply put the library's code in a separate directory, and using Qt Creator and Add library function add it to your project. This can be made cleaner if you create a subdirs project and add the library to it.
## Pros and cons
### Pros
* Anyone can get your project and build it, no need to download and build the library.
### Cons
* Makes the initial build slower, larger and heavier code. (-)

# External library
In this method, the library is built/installed before and then added to be linked to your project.
## How to
You can either build the library yourself (qmake -> make -> make install) or install a pre-built package (which doesn't exist yet). Then link it as an external library.

## On Linux systems
Installing the library stores the shared object (.so files) in the common library directory (usr/lib) and header files to /usr/include/TarnaBot, which are set as library path and include path, respectively.

## On Windows systems
The library is installed to Program Files\TarnaBot and can be added from there.

## Pros and cons
### Pros
* Less code size
* Faster build time
### Cons
* Other users of your project need TarnaBot installed on their systems.