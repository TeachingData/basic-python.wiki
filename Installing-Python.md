# Installing Python
<sup><sub>Using an IDE is recommended for this course. [PyCharm](https://www.jetbrains.com/help/pycharm/installation-guide.html) is a good choice through the Github Education Pack but there are also many other good choices so those install instructions will not be included.</sub></sup>

1. Installing [Python on Apple](#Apple_Install)
2. Installing [Python on Windows](#Windows_Install)
-----

## Apple Install

Macbooks & iMacs already have at least Python 2.7, their partial built on them so it should be left alone, but most still require installing Python 3 separately. The easiest and best method is to use [homebrew](https://brew.sh/#install). Start, by opening **Terminal** 

![Terminal](https://github.com/TeachingData/class-reading-notes/blob/main/Image_Files/Mac_Finder_Terminal.PNG?raw=true)

then run the following two commands to add homebrew. Note the first one will walk you through the installation and can take a minute while the 2nd just adds Homebrew to your PATH:

````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"

export PATH="/usr/local/opt/python/libexec/bin:$PATH"
````

Then to add Python 3 we just use:

````
brew install python
````

**That's it.** You can check if it is working by running `python3 --version` to see if that shows *Python 3.7* or greater.
-----

## Windows Install

// Add instructions here

If you want to install the recommended IDE (PyCharm) you can [follow the directions on their website](https://www.jetbrains.com/help/pycharm/installation-guide.html).