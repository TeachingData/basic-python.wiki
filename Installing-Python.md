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

Though *nix systems are still the main machines of servers and data systems, Windows has been improving its use as a development platform. Meaning that you can now just install Python directly from the Windows store:

1. Install the Python app - make sure it is the Python Foundation (free) one

![Windows Store](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/MS_Store_Python.PNG)

2. You can now check if the REPL is working

![Python REPL](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/Python_3_9_program.PNG)

3. Also using Powershell (not command prompt) you can check if its works from the command line (and see the version). Note: if you have multiple versions the standard way is to set the pathname of one to "python" and the other "python3".

![commandline](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/Python_3_commandline.PNG)