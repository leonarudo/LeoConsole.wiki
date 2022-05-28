# Default Commands

![LeoConsoleExample](https://github.com/BoettcherDasOriginal/LeoConsole/blob/main/readme/lc_helpExample.png)

## Further information
* [rmtrash](#rmtrash)
* [lang](#lang)
* [dpkg](#dpkg)

***

## rmtrash
Removes a file or directory to the recycle bin: ``data/trash/``

### Usage
- ``rmtrash 'Path'`` -> deletes the given file or directory
- ``rmtrash 'Path1' 'Path2'`` -> deletes the given files or directorys
- ``rmtrash 'Path1' 'Path2' 'Path3'`` -> deletes the given files or directorys
- ...

## lang
Sets the localisation language. <br>
The localization language is stored in ``data/var/LeoConsole/config/user.txt``

### Usage
- ``lang`` -> sets the localisation language to ``en`` (English)
- ``lang 'key'`` -> sets the localisation language to the given key. For example: ``lang en``

## dpkg
Settings for the default plugins. <br>
These settings are stored in ``data/var/LeoConsole/config/dpkg.txt``

### Usage
- ``dpkg`` -> shows all default plugins and all disabled ones
- ``dpkg disabel 'pkg name'`` -> disables the given default plugin
- ``dpkg enabel 'pkg name'`` -> enabeles the given default plugin
