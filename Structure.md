_The structure of your project using Tethys framework:_

The recommended way to install Tethys is as a submodule in your project's folder.

First of all you need a folder where you develop your project (containing 1-n "modules" and 0-n "skins"). Let's call this folder "myProject". You probably want to version-control it, so make it a repository.

In this repository you [[create submodules|https://github.com/GitFabian/Tethys/wiki/How-to-install-Tethys#creation-of-git-submodules]] for the Tethys framework and the Tethys Help:

    C:\...\myProject
    C:\...\myProject\Tethys (git-submodule)
    C:\...\myProject\tethys_help (git-submodule)

> The script [["install_bare_tethys_here.cmd"|https://github.com/GitFabian/Tethys/blob/master/demo/scripts/install_bare_tethys_here.cmd]] does all that installations for you.

If for any reason you need a different file structure you can freely distribute the three repos on your harddrive, as long as the internal structure is intact:

    C:\...\myProject\modules
    C:\...\myProject\skins
    C:\...\myProject\config_start.php (containing a reference to the Tethys-rootfolder)

    C:\...\Tethys\core
    C:\...\Tethys\demo
    C:\...\Tethys\config_start.php

    C:\...\tethys_help

&Rarr; Read [[how to install Tethys]]