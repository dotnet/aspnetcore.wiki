On July 16th, 2020, the Blazor team will be hosting a virtual 24-hour Blazor sprint.

# Introduction

### **What's a sprint?**

A sprint is an in-person or virtual event where community members can contribute to the Blazor project, with the help of Blazor maintainers.

### **Who can participate in the sprint?**

Participation is open to anyone with experience developing C# and familiarity with Blazor.

### **How do I sign up?**

To sign up for the event, **fill out [this form](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR5N4Dc388I1CsIrnDeRfGyZUNVpTSE5ROVNKRUxQU04zSFNPSUwzTUpEQy4u).**

### **What should I do to prepare?**

Read through this documents which outlines:

- how to set up your development environment
- a walk through of the Blazor codebase
- the criteria for a pull request submission
- issues available to work on

It's recommended that you read through the first three sections before the day of the event to get familiar with the process and expectations. You can review the first section to identify issues to work on.

### Where should I go for help?

In addition to asking questions on the GitHub issue or pull request you are working on, you can ask questions on [the Blazor Gitter](https://gitter.im/aspnet/Blazor).

### What happens after my PR is merged?

Once your pull request has been successfully implemented, reviewed, and merge it'll ship in an upcoming release of .NET. To figure out what release your PR will ship in, you can check the "Milestone" attribute on the PR to determine the version it will be released under. You'll receive a shout-out on the release blog post for that version.

### What kind of help will mentors provide during the sprint?

Mentors are available to help you set up your development environment, guide you if you are stuck debugging, help out with the design process, and more. During the sprint, mentors will be focusing on helping participants who are working on pull requests. If you need help with a general Blazor issue or have an unrelated bug to discuss, please open an issue in this repo.

# **Setting up your development environment**

To get started contributing to Blazor, you will need to build the [ASP.NET Core repo](https://github.com/dotnet/aspnetcore) locally.

Some pre-requisites that you will need before getting started:

- A development machine with reasonable specs to build a multi-project solution
- Visual Studio or VS Code
- git

1. Begin by cloning the dotnet/aspnetcore repo ([https://github.com/dotnet/aspnetcore](https://github.com/dotnet/aspnetcore)) to your local machine.
2. Install the pre-requisites need to build a repo by following these instructions ([https://github.com/dotnet/aspnetcore/blob/master/docs/BuildFromSource.md#install-pre-requisites](https://github.com/dotnet/aspnetcore/blob/master/docs/BuildFromSource.md#install-pre-requisites)).
  1. Take advantage of the install scripts located in the `eng/scripts` directory for installing Visual Studio, the JDK, and Google Chrome if they are not already installed on your machine.
3. Blazor&#39;s sources are locating in the `src/Components` directory. See the &quot;Project conventions and source map&quot; section for more info.

# **Project conventions and source map**

Blazor&#39;s sources are located in [https://github.com/dotnet/aspnetcore](https://github.com/dotnet/aspnetcore) along with the rest of the ASP.NET Core&#39;s sources in a mono repo. Here is a map of the Blazor&#39;s sources:

/src/Components

+---Analyzers

Microsoft.AspNetCore.Components.Analyzers - Roslyn analyzers for Components.

+---Authorization

Microsoft.AspNetCore.Components.Authorization - Authentication and authorization support for Blazor applications.

+---Components

Microsoft.AspNetCore.Components - Contains the core abstractions for the component programming model

+---Forms

Microsoft.AspNetCore.Components.Forms - Forms and validation support

+---Samples

Sandbox apps to test local changes.

+---Server

Contains support for Blazor Server.

+---test

¦ +---E2ETest

Seleniun based integration tests

¦ +---testassets

¦ +---BasicTestApp

Test app used in the integration tests. You&#39;d likely add additonal end-to-end tests to this project.

+---Web

Microsoft.AspNetCore.Components.Web - Contains form and input components, browser events etc

+---Web.JS

Typescript project that produces blazor.server.js and blazor.webassembly.js

+---WebAssembly

+---DevServer

Blazor WebAssembly dev server. Used to run standalone WASM apps when you do `dotnet run`

+---JSInterop

Microsoft.JSInterop.WebAssembly - WebAssembly specific JSInterop abstractions

+---Server

Microsoft.AspNetCore.Components.WebAssembly.Server - Implementations for hosting a Blazor WebAssembly application in an ASP.NET Core application

+---testassets

WebAssembly specific test projects. Also used in integration testing

+---WebAssembly

Microsoft.AspNetCore.Components.WebAssembly - WebAssembly hosting model implementation

+---WebAssembly.Authentication

Microsoft.AspNetCore.Components.WebAssembly.Authentication - Authentication support for Blazor WebAssembly applications

When using Visual Studio for your development, use the Components.sln or Components.NoDeps.slnf file. It should load all the projects you would need to contribute to Blazor.

Building ASP.NET Core requires exact versions of the .NET Core SDK. Running build.cmd or build.sh will install the SDK in the $Repo\_Root/.dotnet directory. In addition, build artifacts including binaries and packages produced from building projects are written to the the $Repo\_Root/artifacts directory.

By default, running the build[cmd|sh] will only compile code without running tests. To run tests, use build[cmd|sh] -test. Running these commands in the Components directory will only run tests for the Blazor parts of the product. For most contributions this should suffice.

When contributing code, here are some here are some conventions to keep in mind

  - Ensure the formatting adheres to our editor config
  - Make sure that tests properly dispose of resources
  - Verify that the code compiles and tests run.
  - Follow our coding guidelines as listed here: [https://github.com/dotnet/aspnetcore/wiki/Engineering-guidelines#coding-guidelines](https://github.com/dotnet/aspnetcore/wiki/Engineering-guidelines#coding-guidelines) and [https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md](https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md)
  - When making changes to a public API surface, follow the instructions listed in [https://github.com/dotnet/aspnetcore/blob/master/docs/ReferenceAssemblies.md](https://github.com/dotnet/aspnetcore/blob/master/docs/ReferenceAssemblies.md)

# **How to submit a PR and expectations**

Finding an issue to work on

Before starting work, it&#39;s worth making sure that your change is likely to be accepted. We recommend:

- In most cases, it&#39;s best to find an existing issue to work on. Try looking at the lists of [good first issues](https://github.com/dotnet/aspnetcore/issues?q=is%3Aopen+is%3Aissue+label%3Aarea-blazor+label%3A%22good+first+issue%22) and [help wanted](https://github.com/dotnet/aspnetcore/issues?q=is%3Aopen+is%3Aissue+label%3Aarea-blazor+label%3A%22help+wanted%22). When you find one you&#39;d like to work on, post a message to the issue saying you&#39;re getting started to be sure you&#39;re not duplicating effort with others.
- If you want to work on something that has no existing issue, or the existing issue isn&#39;t labelled [help wanted](https://github.com/dotnet/aspnetcore/issues?q=is%3Aopen+is%3Aissue+label%3Aarea-blazor+label%3A%22help+wanted%22), then please contact someone on the Blazor team to check whether it&#39;s an area we&#39;re ready to accept changes in.

Before starting to write code

If you&#39;re going to do a meaningful amount of work on an issue, or if your contribution will involve any changes to Blazor&#39;s public APIs, you should first post a description of your planned approach on the issue and speak with a Blazor team member about it.

All merged contributions will end up in many thousands of projects and will run on millions of end-user machines. Any APIs you add will have to be supported by Microsoft for many years. We have to be sure that it&#39;s secure, will perform well, will make sense to other developers, and fits in with longer-term plans for how the framework should evolve. That&#39;s why we&#39;re very careful about what gets added! Since you&#39;re also invested in the long-term success of Blazor, we hope you agree with these goals.

Example of an ideal contribution:

- You find an existing issue with the &quot;help-wanted&quot; label or discuss with the Blazor team to agree on adding a new issue with that label
- You post a high-level description of how it will be implemented, and receive a positive acknowledgement from the team before getting too committed to the approach or investing too much effort implementing it
- You add test coverage following existing patterns within the codebase
- Your code matches the existing syntax conventions within the codebase
- Your PR is small, focused, and avoids making unrelated changes

Examples of problematic contributions that are unlikely to be accepted:

- Changes that break backward compatibility
- Changes that are only wanted by one person/company. Changes need to benefit a large enough proportion of all Blazor developers.
- Changes that add entirely new feature areas without prior agreement
- Changes that are mostly about refactoring existing code or code style
- Very large PRs that would take hours to review (remember, we&#39;re trying to help lots of people at once). For larger work areas, please discuss with us to find ways of breaking it down into smaller, incremental pieces that can go into separate PRs.

# **Available issues to work on**

To get started, you&#39;ll need to find an issue you&#39;re interested in working in. Issues that are available for community contribution are labeled with the &quot;help wanted&quot; tag on GitHub. [This GitHub query](https://github.com/dotnet/aspnetcore/issues?q=is%3Aopen+is%3Aissue+label%3Aarea-blazor+label%3A%22help+wanted%22) lists all the issues that are available to work on.

Each issue has a designated mentor on the maintainer team. This mentor is responsible for answering your questions about the issue, reviewing the PR, connecting you with other mentors on the team who are subject matter experts on the issue, driving the PR to completion (with your help!), and anything else you need.

Note: Each set of issues has a designated mentor for each timezone. If you&#39;re based in the Eastern hemisphere, Javier and Steve are your go-to mentors. If you&#39;re based in the Western hemisphere, Safia and Pranav are your go-to mentors.

| **Mentor** | **Issues** |
| --- | --- |
| Javier (javiercn) / Pranav (pranavkm) | [23572](https://github.com/dotnet/aspnetcore/issues/23572), [23082](https://github.com/dotnet/aspnetcore/issues/23082), [22895](https://github.com/dotnet/aspnetcore/issues/22895), [22679](https://github.com/dotnet/aspnetcore/issues/22679), [20935](https://github.com/dotnet/aspnetcore/issues/20935), [20859](https://github.com/dotnet/aspnetcore/issues/20859), [12376](https://github.com/dotnet/aspnetcore/issues/12376), [10476](https://github.com/dotnet/aspnetcore/issues/10476), [9256](https://github.com/dotnet/aspnetcore/issues/9256)  |
| Safia (captainsafia) / Steve (SteveSandersonMS) | [18539](https://github.com/dotnet/aspnetcore/issues/18539), [12238](https://github.com/dotnet/aspnetcore/issues/12238), [11414](https://github.com/dotnet/aspnetcore/issues/11414), [8904](https://github.com/dotnet/aspnetcore/issues/8904), [8158](https://github.com/dotnet/aspnetcore/issues/8158), [7206](https://github.com/dotnet/aspnetcore/issues/7206), [6218](https://github.com/dotnet/aspnetcore/issues/6218), [5590](https://github.com/dotnet/aspnetcore/issues/5590), [6921](https://github.com/dotnet/aspnetcore/issues/6921) |

To get started with contributing:

1. Set up your development environment based on the instructions above.
2. Find an issue in the query above that you are interested in working in.
3. Post a GitHub comment on the issue saying you&#39;re interested in working on it.
  1. Mention the mentor assigned to the issue in the comment.
  2. If you have some ideas on how a particular issue should be resolved, post these ideas in the comment.
  3. If you have some questions about the issue, add these as well.
4. If your issue doesn&#39;t require any design work, this is where the coding starts.
5. If your issue does require some design work, you should find your mentor on the Team&#39;s channel to flesh out elements of the design before coding.
6. Code up your PR keeping the guidelines above in mind.
7. Submit the PR for review and mention your mentor in the open PR.