_The structure of your project using Tethys framework:_

First of all you need a folder where you develop your project (containing 1-n "modules" and 0-n "skins"). Let's call this folder "myRepo" as you probably want to version-control it. You could as well name it "myProject" but as we will have up to three different repositories in your project's folder we need this name for the root of your project:

    C:\...\myProject
    C:\...\myProject\myRepo
    C:\...\myProject\Tethys
    C:\...\myProject\help

This structure can be completely different and distributed over your harddrive (e.g. you have several projects using Tethys) as long as the file- and subfolder-structure of "myRepo" is exactly like this:

    C:\...\myRepo\config_start.php (containing a reference to the Tethys-rootfolder)
    C:\...\myRepo\modules
    C:\...\myRepo\skins

&Rarr; Read [[how to install Tethys]]