One of the goals of our current development efforts is to create a great command line experience. Part of that are the following:

###K command

The k command is your entry point to the runtime. To run an application you can use ```k run``` to build you can use ```kpm build```, and all other commands that are about taking your application and running it. If you use ```kvm install``` or ```kvm upgrade``` then a k.cmd is on your path and you can use it wherever you need to.

###[KVM - K Version Manager](https://github.com/aspnet/Home/wiki/Version-Manager)

The version manager, KVM.cmd, is the command used to get the runtime and manage multiple versions of it being on the machine at the same time. With it you can upgrade to the latest version and switch between versions as required.

###[KPM - K Package Manager](https://github.com/aspnet/Home/wiki/Package-Manager)

The package manager, kpm, is the command to restore packages, install packages, pack your application for deployment, etc. Anything to do with using packages or packaging your application.