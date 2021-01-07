For the first weeks of class we will use a public REPL to practice SQL/DB (using SQLite) - including a [Practice Assignment](https://repl.it/@jsgreenwell/SQLStatementPractice#main.sql) and a [JOIN Lecture](https://repl.it/@jsgreenwell/JoinLecture).

You will need SQLite for assignments and SQLite Studio helps a great deal in testing/working on a DB directly. There are two parts to installing SQLite (we will use a REPL.it)
1. [Installing SQLite Database](#SQLite_Database)
2. [Installing the GUI: SQLite Studio](#SQLite_Studio)

-----

### SQLite Database
<sup><sub>All command are done with **Powershell and not Command Prompt** as this would be the same commands on Apple (when using Terminal. However, feel free to use your OS's GUI to make/unzip items.</sub></sup>
We will cover why and what SQLite is in class. To install it is fairly simple: download the correct zip and unzip it. Step by Step:

<ins>**On Mac/Macbook: It's installed by default.**</ins> So you should only need to update it with the homebrew command in Terminal (`brew upgrade sqlite3`) - or if you have an old OS version install it with homebrew (`brew install sqlite3`).

<ins>**On Windows**</ins>

1. Create a directory in your home directory (`C:\users\USERNAME`) or the root directory (both: `C:\`) - the example uses root:

![create directory](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/ps_mkdir.PNG)

2. Download the SQLite binaries for your system (Windows 64)

![Windows 64 Sqlite](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/SQLite_Windows.PNG)

3. Unzip them in our directory and its installed

4. Add it to your path by opening your environmental variables and editing Path (add its location as New Path)

![search](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/path_var_search.PNG)

![Environmental](https://raw.githubusercontent.com/TeachingData/class-reading-notes/main/Image_Files/add_environmental_var.PNG)

That's it - its ready to run.
-----

### SQLite Studio