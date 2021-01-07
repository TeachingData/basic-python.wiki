Welcome to the basic-python wiki!

This will contain the basic info for the class and schedule (complete with homework assignment times).

### Installing Python and PyCharm

<ins>**Installing Python on Macbooks/iMacs:**</ins>

These already have at least Python 2.7, which are part of their systems use and should be left alone, so we will focus on installing Python 3 with [homebrew](https://brew.sh/#install) (the easiest and best method) - if you have homebrew you can skip to the "brew" commands. First Open **Terminal** then run the following two commands to add homebrew. Note the first one will walk you through the installation and can take a minute while the 2nd just adds Homebrew to your PATH:

````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"

export PATH="/usr/local/opt/python/libexec/bin:$PATH"
````

Then to add Python 3 we just use:

````
brew install python
````

That's it. You can check if it is working by running `python3 --version` to see if that shows *Python 3.9* (or whatever the latest is). Then just follow the instructions for [installing PyCharm](https://www.jetbrains.com/help/pycharm/installation-guide.html) if you wish to use 
that as your IDE (its recommended).

<ins>**Installing Python on Windows**</ins>

// Add instructions here

If you want to install the recommended IDE (PyCharm) you can [follow the directions on their website](https://www.jetbrains.com/help/pycharm/installation-guide.html).

### Todo: 
- Move instructions to "Installing Python Page" (one for Mac? one for Windows?)
- Add basic tool setup page
- Add using Github (download directly & with PyCharm)
- Add schedule page
- Add quick "when its due" to this (synopsis)
- Add some images and other details
