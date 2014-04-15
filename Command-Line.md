One of the goals of our current development efforts is to create a great command line experience. Part of that are all the following:

###[KVM - K Version Manager](https://github.com/aspnet/Preview/wiki/Version-Manager)

The version manager, KVM.cmd, is the command used to get the runtime and manage multiple versions of it being on the machine at the same time. With it you can upgrade to the latest version and switch between versions as required.

###K command

The K command is your entry point to the runtime. To run an application you can use ```K run``` to build you can use ```K build```, and all other commands that are about taking your application and running it. If you use ```kvm setup``` then a K.cmd is on your path.

####Packing for deployment

The ```K pack``` command will create a directory containing the closure of all dependencies your application has, including the runtime you used to run pack, and the source code. This directory could then be moved to a server and run without any extra components.

###Scaffolding a new app


