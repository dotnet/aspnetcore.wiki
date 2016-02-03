# ASP.NET Core 1.0 Schedule and Roadmap

Below is the schedule and roadmap for ASP.NET Core 1.0. Please note that these dates and feature plans are all subject to change. As with any project of this size it is difficult to predict exactly when things will land. Even so, we think it's important to be as open and transparent as possible about our plans so that our users can have the right expectations and create their plans accordingly.

## Schedule
|Milestone|Release week|
|---------|------------|
|Beta6    | 27 Jul 2015|
|Beta7    |  2 Sep 2015|
|Beta8    | 15 Oct 2015|
|RC1      |    Nov 2015|
|RC2      |    [TBD](https://blogs.msdn.microsoft.com/webdev/2016/02/01/an-update-on-asp-net-core-and-net-core/)     |
|1.0.0    |    [TBD 2016](https://blogs.msdn.microsoft.com/webdev/2016/02/01/an-update-on-asp-net-core-and-net-core/)|

The November release candidate (RC1) will be a supported and production ready cross-platform release. Depending on feedback from RC1 we will ship additional release candidates as necessary.

## Milestone Themes

### Beta6 - Localization, Servicing, .NET 4.6 support, and more

In Beta6 we are working on supporting localization in the new request pipeline. We are also working to enable patching and servicing of the runtime including adding support for strong-naming assemblies. In Beta6 you will be able to target .NET 4.6 using the .NET Execution Environment (DNX). We will do work on response buffering and caching (via HTTP.SYS on Windows) and add distributed caching support via SQL Server.

Planned features:  [Runtime](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A1.0.0-beta6), [MVC](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A6.0.0-beta6), [Razor](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A4.0.0-beta6), [Identity](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A3.0.0-beta6)

### Beta7 - Cross-platform

The primary focus for Beta7 will be to enable cross-platform development on .NET Core. This includes shipping the .NET Core based .NET Execution Environments for Mac and Linux, enabling the basic developer workflows and also setting up the acquisition story.

Planned features: [Runtime](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A1.0.0-beta7), [MVC](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A6.0.0-beta7), [Razor](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A4.0.0-beta7), [Identity](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A3.0.0-beta7)

### Beta8 - Feature complete!

Beta8 is the last major feature milestone planned before moving into a stabilization phase for RC1. We will work on enabling complete end-to-end experiences in Visual Studio and Visual Studio Code. We expect cross-platform .NET Core to be feature complete at this point.

Planned features: [Runtime](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A1.0.0-beta8), [MVC](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A6.0.0-beta8), [Razor](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A4.0.0-beta8), [Identity](https://github.com/issues?utf8=%E2%9C%93&q=user%3Aaspnet+is%3Aissue+label%3Aenhancement+milestone%3A3.0.0-beta8)

### RC1 - Stabilization

The focus for RC1 will be on polishing existing features, responding to customer feedback and improving performance and reliability. The goal is for RC1 to be a stable and production ready release.

### RC2 - Move to .NET Core CLI and .NET Platform Standard

For RC2 we will move ASP.NET Core 1.0 to be based on the new [cross-platform .NET Core command line toolchain](https://github.com/dotnet/cli).

## Future Work

The following features unfortunately won't make it into the initial RTM release. We are tentatively planning on shipping them in the initial feature release after RTM, during <span title="Calendar based">Q3<sup>*</sup></span> of 2016:
- Visual Basic support
- SignalR 3
- Web Pages 4



<em><sup>*</sup> References to yearly quarters (Q1, Q2, Q3, Q4) are calendar-based</em>