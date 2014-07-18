Using KVM, users can install/update multiple versions of KRE on their machine while also manage the version to be currently used for running projects. Visual Studio 2014 CTP1 and CTP2 ship with a respective version of KRE which the user might choose to update. Since there is no current support to do that in Visual Studio, we need to use KVM to update the KRE on the machine. When KRE is installed on the machine, an alias is associated with it as a friendly name for future operations. Visual Studio works with the version of KRE that is set to the alias name ‘default’. Using KVM users can set any version of KRE to ‘default’ alias to be used by Visual Studio. 

In a scenario where users have installed multiple versions of KRE on the machine via KVM, 
* Run 'kvm list' to see which versions of KRE are installed
* Set the alias to default for the version that the users want Visual Studio to use. To do that run, 'kvm alias default <version>'. For example 'kvm alias default 1.0.0-alpha3-10134'. This should set the Visual Studio to use build 10134 of KRE
* Restart Visual Studio and view the properties of a project to see the build of KRE is running against. It should be the one that is set to 'default' alias

For more help on KVM refer this post : https://github.com/aspnet/Home/wiki/Version-Manager