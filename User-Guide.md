# User Guide
The user guide explains the use of LeoConsole and the standard functions. <br> 
It also goes into more detail about how LeoConsole works.

***Note:** The user guide is currently a work in progress*

# Contents
* [First Start](#first-start)
  * [The User](#the-user)
* [The terminal](#the-terminal)
* [Plugins and Commands](#plugins-and-commands)
  * [Plugins](#plugins)
  * [Commands](#commands)
* [The Save Path](#The-Save-Path)

# First Start
![First Start Example](https://github.com/BoettcherDasOriginal/LeoConsole/blob/main/readme/lc_firststartExample.png)

When LeoConsole is started for the first time, it sets itself up. The only thing the user has to do at the beginning is to create a root user.
Then only the automatic installation of the default plugins follows and LeoConsole is ready to use!

## The User
Each user has a name, a password and a greeting. <br>
The greeting is always displayed after you have logged in. <br>
The username must be unique.

# The terminal
![Terminal Example](https://github.com/BoettcherDasOriginal/LeoConsole/blob/main/readme/lc_startExample.png)

LeoConsole's terminal is quite simple, but supports many functions by default. <br>
Colored Output, multiple arguments, arrow-up history and tab-completion are already implemented. <br>
[ILeoConsole.dll](https://github.com/BoettcherDasOriginal/LeoConsole/wiki/plugin-api) also provides all these functions for the plugins.

# Plugins and Commands
## Plugins
If you want to extend LeoConsole, you can do it through plugins. <br>
You can use plugins developed by others or you can develop your own plugin. <br>
See [Plugin Tutorial](https://github.com/BoettcherDasOriginal/LeoConsole/wiki/plugin-tutorial) for more information.

## Commands
What is a console without commands? Right, nothing! <br>
Therefore LeoConsole already contains many commands by default! <br>
See [Commands](https://github.com/BoettcherDasOriginal/LeoConsole/wiki/commands) for a list of all default commands.

# The Save Path
LeoConsole stores all sorts of stuff in its installation directory in the ``data/`` folder.

![Data ls](https://github.com/BoettcherDasOriginal/LeoConsole/blob/main/readme/lc_dataExample.png)

* ``pkg/`` -> stores data for the default plugin manager
* ``plugins/`` -> this is where your plugins go
* ``tmp/`` -> just temporary files
* ``trash/`` -> the recycle bin
* ``user/`` -> user information
* ``var/`` -> general data storage for plugins and configurations