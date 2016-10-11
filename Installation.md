## Installation
### Requirements
* **Linux**
* **gcc**, **make** and **standard C libraries**
* **glib** and development libraries
* **graphviz** and development libraries
* **gtk2** and development libraries
* **gtksourceview** and development libraries
* **goocanvas** and development libraries

On Ubuntu Linux (preferred distribution at my university) the following commands *should* cover them all (though I am unsure of the package names as I do not use Ubuntu):

    sudo apt-get install build-essential
    sudo apt-get install libglib2.0 libglib2.0-dev
    sudo apt-get install graphviz graphviz-dev
    sudo apt-get install libgtk2.0 libgtk2.0-dev
    sudo apt-get install libgtksourceview2.0 libgtksourceview2.0-dev
    sudo apt-get install libgoocanvas2.0 libgoocanvas2.0-dev

### Compiling
Navigating to the projects root directory, running `make` will compile the source and output executable files to the `Executable/` directory from which it can be run. Running `make install` as root will install the URMulator.

If you have any trouble compiling or running the program contact me at <laleksic@mail.ru>.