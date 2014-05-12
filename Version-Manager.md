One of the main goals of this project is to work with teams across Microsoft to provide a side-by-side .NET Framework. However, when you have side-by-side capable frameworks and tools there is a bootstrapping problem of getting and selecting the correct version of the K Runtime (KRE) to run them all.

The version manager helps with this by retrieving versions of the KRE, using NuGet.exe, and allowing you to switch between versions when you have multiple on your machine. It is also added to your path to allow executing commands from anywhere on your machine.

#Installing

To set up the version manager you should clone this repository and run the kvmsetup.cmd file

This will:
* Copy the kvm files into `%USERPROFILE%\.kre\`
* Add the .kre directory to your users path

**NOTE: setting up KVM does just that, sets up KVM. It doesn't install any version of the KRE by default. To install the runtime you use one of the commands below.**

You can now view the kvm help text by running ```kvm``` or ```kvm help```. The help will show you the various options and tell you what they do.

#Using the version manager

Once setup is complete you will have kvm.cmd on your path that you can use to execute all the following commands:

* ```LIST```: Lists the versions of the KRE that are on the current machine.
* ```USE <version|alias>```: The specified version of the KRE will be used when you use a K command such as ```K run``` or ``K web```
  + **-p|-persistent** : Persists this setting via your user path, without this the given version will only be used for the life of the current prompt.
  + **-g|-global** : Used with -p to persist the version to the machine wide path instead of your user path.
  + **[-x86][-x64] [-svr50][-svrc50]** : Specify these to use that particular bitness or CLR. -svr50 is desktop and -svrc50 is Core CLR
* ```UPGRADE```: Gets the latest KRE and adds it to the .kre folder, it also makes it the default if you do not specify a KRE version using ```kvm use```.
  + **-g** : Installs in a global locations instead of in the user profile, currently in Program Files.
  + **[-x86][-x64] [-svr50][-svrc50]** : Specify these to use that particular bitness or CLR. -svr50 is desktop and -svrc50 is Core CLR
* ```INSTALL <version>```: Gets the specified version and adds it to the .kre folder. Makes it the default for the life of the current command prompt.
  + **-g** : Installs in a global locations instead of in the user profile, currently in Program Files.
  + **[-x86][-x64] [-svr50][-svrc50]** : Specify these to use that particular bitness or CLR. -svr50 is desktop and -svrc50 is Core CLR
* ```ALIAS <name> <version>```: Allows you to use ```kvm use <name>``` instead of writing the full version. There is an alias called default that will be used whenever you don't specify a version. This alias is updated to the version being installed whenever running upgrade.
  + **[-x86][-x64] [-svr50][-svrc50]** : Specify these to use that particular bitness or CLR. -svr50 is desktop and -svrc50 is Core CLR