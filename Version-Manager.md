One of the main goals of this project is to work with teams across Microsoft to provide a side-by-side .NET Framework. However, when you have side-by-side capable frameworks and tools there is a bootstrapping problem of getting and selecting the correct version of the runtime to run them all.

The version manager helps with this by retrieving versions of the runtime, using NuGet.exe, and allowing you to switch between versions when you have multiple on your machine. It is also added to your path to allow executing commands from anywhere on your machine.

#Installing

To setup the version manager you get the [kvm.cmd file](https://gist.github.com/loudej/def309d3d43e8b29d457/raw/kvm.cmd) and run ```kvm setup```.

This will:
* Download the latest version of the runtime into "%USERPROFILE%\\.k\"
* Uses powershell to add the .k directory to your users path
* Crossgens the runtime, crossgen is native image generation for Core CLR

The following command downloads the cmd and runs the setup command for you if you want to use it as a shortcut

```
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "(New-Object System.Net.WebClient).DownloadFile('https://gist.github.com/loudej/def309d3d43e8b29d457/raw/kvm.cmd', 'temp.cmd'); .\temp setup; del temp.cmd"
```

#Using the version manager

Once setup is complete you will have a kvm.cmd and a k.cmd on your path. When you ran ```kvm setup``` a version of the runtime was installed, and this version will be the version used if you use ```k run``` or one of the other k commands. You can update the default to the latest version by using ```kvm upgrade```.

To install a specific version you can use ```kvm install <version>```. This will download the version specified. The installed version will be used when you run k for the life of this command line shell, but not the global default.

To switch between two different versions of the runtime you can use ```kvm use <version>```. This command sets the version that will be used when running k in this instance of your command line shell.

You can alias a particular version of the runtime using ```k alias <name> <version>```. This will allow you to ```kvm use <name>``` instead of writing the full version. There is an alias called default that will be used whenever you don't specify a version. This alias is updated to the version being installed whenever running upgrade or setup.

