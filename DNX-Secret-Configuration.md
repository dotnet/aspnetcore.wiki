#*This documentation is now out of date. For updated documentation about user secret configuration visit https://docs.asp.net/en/latest/security/app-secrets.html*

When developing modern web applications developers often want to leverage authentication systems such as [OAuth](http://en.wikipedia.org/wiki/OAuth). One of the defining features of these authentication schemes is shared secrets that your application and the authenticating server must know. Today when developing applications it is common to accidentally check this into source control, which is problematic if you are using public source control like GitHub that allow anyone to see the secrets you checked in.

The configuration system that is used by default in DNX based applications is designed to guide developers away from checking in these secrets. In this document we will talk about how we help this problem.

#Use the Environment

The first feature provided by the stack to help you avoid checking in secrets is the inclusion of environment variable backed configuration that can overwrite files. To use this you setup your configuration to look like this:

```csharp
var configuration = new Configuration();
configuration.AddJsonFile("config.json");
configuration.AddEnvironmentVariables();
```

With this configuration you can overwrite any config key by setting an environment variable of the name. For example, if you are using `Data:DefaultConnection:ConnectionString` and you have that key in both config.json and an environment variable then the environment variable will win. So I can have a connection string in my config.json that uses integrated authentication to a dev only database and then set an environment variable on my test, staging, and prod servers to connect to an appropriate database for that environment.

This is used to move environment specific configuration into the environment that it is part of, and nowhere else.

#Use the secrets API

The second feature that the configuration system provides is a user secrets configuration system which is designed to store development configuration values in a location that's outside of your projects source tree. The user secrets configuration system comes in two parts, a global tool and a `ConfigurationSource`. The global tool allows you to manage secrets (add, remove, list) whilst the `ConfigurationSource` adds the values stored into the configuration system so that you can pass them to whatever APIs require them.

##Global Tool

Global tools are DNX console applications (in a NuGet package) that are installed globally and runnable from your command line. If you are using Visual Studio then the tool should already be installed for you, if not then run:

`dnu commands install Microsoft.Extensions.SecretManager`

Once you have that you should be able to run `user-secret -h` and see output similar to:

```
Usage: user-secret [options] [command]

Options:
  -?|-h|--help  Show help information
  -v|--verbose  Verbose output

Commands:
  set     Sets the user secret to the specified value
  help    Show help information
  remove  Removes the specified user secret
  list    Lists all the application secrets
  clear   Deletes all the application secrets

Use "user-secret help [command]" for more information about a command.
```
The tool operates on project specific configuration settings that are stored for your user account. So you must either be in a directory with a project.json or you must provide the `--project` switch which is a path to a project.json. The tool will then lookup the value of the `<SuperSecretStuffId>` using the value of `userSecretsId` in your project.json.

##Configuration source

The second part of this feature is retrieving secret values, which you configure like this:

```csharp
var configuration = new Configuration();
configuration.AddJsonFile("config.json");
configuration.AddUserSecrets();
configuration.AddEnvironmentVariables();
```

This adds any user secrets you have to the configuration object so that you can retrieve and use them with the normal configuration APIs. Note: The order of the configuration.Add* functions defines the precedence of the values you get from configuration. In the above example Environment Variables overwrite any User Secrets or Json File values.

#How it works

Before this point we haven't talked about where the values are actually stored, and there is a reason for this. We want to provide a surface area that can be treated as a black box for all intents and purposes. So you should be able to use the APIs and global tool without really worrying about where the values are stored, what format they are in, etc.

But for those that are curious the values are stored in a json configuration file in your users profile. Specifically

* Windows: `%APPDATA%\microsoft\UserSecrets\<applicationId>\secrets.json`
* Linux: `~/.microsoft/usersecrets/<applicationId>\secrets.json`
* Mac: `~/.microsoft/usersecrets/<applicationId>\secrets.json`

The applicationId comes from your project.json, and can be whatever you like but should be unique to your application unless you have a specific reason for it not to be.

It's entirely possible that we will change the file format or move things around under these APIs. So you shouldn't depend on the location or file contents directly, use the API and tool. An example of a change we might make would be to encrypt the file, which we don't do today.

#Generator support

* Visual Studio: Visual Studio will generate a `<SuperSecretStuffId>` and put it in your project.json if you go through the auth flow of the new web application wizard. It will also put the values you configure in the wizard into your user secret configuration.
* No other generators yet, but if you have one that works feel free to send a PR to add it to this list.
