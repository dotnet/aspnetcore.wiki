The Package Manager (kpm) is responsible for all operations involved with packages in your application. 

###Restore (```kpm restore```)

The restore command will look at the dependencies of your application and download them, adding them to your apps packages directory. It downloads the entire graph of dependencies, even though you only explicitly declare the top level things that you directly depend on.

###Install (```kpm install <package id>```)

NOT YET IMPLEMENTED, but help is still displayed.
The install command will download the given package and add it to your application.

###Pack (```kpm pack```)

The pack command will package your application into a self-contained directory that can be launched. It will create the following directory structure:

* output/
* output/packages
* output/appName
* output/commandName.cmd

The packages directory contains all the packages your application needs to run.

The appName directory will contain all of your applications code, if you have project references they will appear as their own directory with code at this level as well.

The pack command will also hoist any [commands](https://github.com/aspnet/Home/wiki/Project.json-file#commands) from your project.json file into batch files. Running any of these commands is the same as running ```k <command>```.
