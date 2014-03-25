##Core Principles

There are a number of principles that have contributed to shaping the runtime:

* The runtime should be as self-contained as possible. Until the runtime has walked the application dependency tree of your application it cannot know which of the Core CLR packages you want to use, so it cannot load any of them before that. Except for Roslyn, since the dependency resolver that uses Roslyn doesn’t actually load Roslyn until after the dependencies have been walked.

* Dependency Injection through the entire stack. DI is a core part of the KRuntime, and all libraries we build on top of it.

##Layering

[[/images/kruntime.png|alt=KRuntime layer diagram]]

###Layer 0 : Native Process

This is a very thin layer whose responsibility is to find and call the CLR Native host, passing arguments given to the process to the native host to be used by the rest of the stack.
An example of this layer is KLR.exe included in the ProjectK package. KLR.exe would be used for scenarios such as building and running from the command line when self-hosting in development.

####KLR usage:

klr.exe **--core45** **--lib** {paths} **--appbase** {path} **[ProgramName]**
* **--core45 | --net45** : This switch tells KLR.exe which CLR to load, --core45 will tell KLR.exe to load the Core CLR specific Native Host, --net45 would tell it to attempt to load Desktop CLR.
*	**--lib** {paths}  :  Known paths where compiled assembly dll files will load from. These directories are the locations that the Managed Entry Point, Layer 2, can load assemblies from.
*	**--appbase** {path} : Base directory for application, defaults to %CD%
*	**[ProgramName]** : This is the name of an assembly that is in the –lib path and contains Program::Main, defaults to appbase\project.json name. In most cases this name is the application host (Microsoft.Net.ApplicationHost) that contains the loader chain. However, if your application has an entry point and it, as well as all of its dependencies, is compiled into assemblies in the **--libpath** then you can just put the assembly name with the entry point. This skips the loader chain completely and boots your app.

Most of these switches are used by higher pieces of the stack, the only argument used directly by KLR.exe is the CLR switch (--core45 | --net45).

###Layer 1 : CLR Native Host

This layer is the specific to the version of the CLR that you are using and has two main responsibilities:

1. Boot the CLR, how this is achieved depends on the version of the CLR. For Core CLR the process involves loading coreclr.dll, configuring and starting the runtime, and creating the AppDomain that all managed code will run in.

2. Calling the Managed Entry Point, Layer 2. When the entry point of the Native Host returns this process will then cleanup and shutdown the CLR. i.e unload the app domain and stop the runtime.

###Layer 2 : Managed Entry Point

This layer is the first layer that is written in managed code, it is responsible for:

1. Creating the LoaderContainer that will contain the required ILoaders. An ILoader is responsible for loading an assembly by name. When the CLR asks for an assembly to be resolved the LoaderContainer will resolve the required assembly using its ILoaders. 

2. Provide the root ILoader that will load assemblies, and satisfy dependencies, from the provided **--libpath**.

3. Call the main entry point of the provided program. 

###Layer 3: Application host / Application

If a user compiles their entire application to assemblies on disk in the **libpath** then this layer is your application. To do this you pass the name of the assembly containing your applications entry point in the **[ProgramName]** argument and layer 2 will invoke it directly. However, in all other scenarios you would use an application host to resolve app dependencies and run your app. 
Microsoft.Net.ApplicationHost is the application host provided in the runtime, and has a few responsibilities:

1. Walks the dependencies in the project.json and builds up the closure of dependencies the app will use. The dependency walking logic is described in more detail <here> 

2. Adds an ILoader to the LoaderContainer that can load assemblies from various sources, NuGet, Roslyn, etc. 

3. Calls the entry point of assembly name given as the next argument given to KLR.exe   

###Layer 4 : Application

As the name says, this is the developer’s application code when running on the application host.
