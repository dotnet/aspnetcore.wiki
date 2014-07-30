One of the main goals of this project is to work with teams across Microsoft to provide a side-by-side .NET Framework. However, when you have side-by-side capable frameworks and tools there is a bootstrapping problem of getting and selecting the correct version of the K Runtime (KRE) to run them all.

The version manager helps with this by retrieving versions of the KRE, using NuGet.exe, and allowing you to switch between versions when you have multiple on your machine. It is also added to your path to allow executing commands from anywhere on your machine.

#Installing

To set up the version manager you should follow the instructions in the Getting Started section of the Readme of this repo.

Installing KVM will:
* Copy the kvm files into `%USERPROFILE%\.kre\`
* Add the .kre directory to your users path

**NOTE: setting up KVM does just that, sets up KVM. It doesn't install any version of the KRE by default. To install the runtime you use one of the commands below.**

You can now view the kvm help text by running ```kvm``` or ```kvm help```. The help will show you the various options and tell you what they do.

#Using the version manager

Once setup is complete you will have the ```kvm``` command on your path and you can use it to execute all the following commands:

* `kvm upgrade [-x86][-x64] [-svr50][-svrc50] [-g|-global] [-proxy <ADDRESS>]`
  - install latest KRE from feed
  - set 'default' alias to installed version
  - add KRE bin to user PATH environment variable
  - **-g|-global**        install to machine-wide location
  - **-f|-force**         upgrade even if latest is already installed
  - **-proxy <ADDRESS>**  use given address as proxy when accessing remote server
* `kvm install <semver>|<alias>|<nupkg>|latest [-x86][-x64] [-svr50][-svrc50] [-a|-alias <alias>] [-g|-global] [-f|-force]`
  - **<semver>|<alias>**  install requested KRE from feed
  - **<nupkg>**           install requested KRE from package on local filesystem
  - **latest**            install latest KRE from feed
  - add KRE bin to path of current command line
  - **-p|-persistent**    add KRE bin to PATH environment variables persistently
  - **-a|-alias <alias>** set alias <alias> for requested KRE on install
  - **-g|-global**        install to machine-wide location
  - **-f|-force**         install even if specified version is already installed
* `kvm use <semver>|<alias>|none [-x86][-x64] [-svr50][-svrc50] [-p|-persistent] [-g|-global]`
  - **<semver>|<alias>**  add KRE bin to path of current command line   
  - **none**              remove KRE bin from path of current command line
  - **-p|-persistent**    add KRE bin to PATH environment variables persistently
  - **-g|-global**        combined with -p to change machine PATH instead of user PATH
* `kvm list`
  - list KRE versions installed 
* `kvm alias`
  - list KRE aliases which have been defined
* `kvm alias <alias>`
  - display value of named alias
* `kvm alias <alias> <semver> [-x86][-x64] [-svr50][-svrc50]`
  - set alias to specific version