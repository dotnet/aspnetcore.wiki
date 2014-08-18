
##Dependency Resolution

When building an ASP.Net vNext application you will be depending on many packages, more so then in current MVC as the entire stack is divided into packages that don't exist today. When loading an application the runtime will walk the dependency tree and load all the required dependencies. Part of this process is deciding which of the packages will be loaded when there are multiples of the same package in the tree. This happens in almost all trees, especially when you are using packages from the Cloud Optimized subset of the CLR as most packages will end up depending on packages like System.Collections.

###Dependency Loading Rules

There are two main scenarios that the dependency reasons about, nearest-wins and cousin dependencies.

Nearest wins means that we prefer versions that are closer to the application, but only if they are an ancestor of the dependency being rejected.

[[/images/nearestWinsApp.png|alt=Application using nearest wins]]

**FIGURE 1 APPLICATION USING NEAREST WINS**

In the Figure 1, the green packages (A and B 2.0) would be loaded, whilst the orange package (B 1.0) would be ignored. This is because a direct parent of “B 1.0” depends on a different version of B, and we prefer that one.

**Nearest Wins allows a package/application to override any particular version of a package in its dependency tree by directly depending on the version it wants.**

[[/images/nearestWinsPackage.png|alt=Package using nearest wins]]

**FIGURE 2 PACKAGE USING NEAREST WINS**

In Figure 2 package A is stating that it wants to use Package C 2.0 even though B depends on 1.0. Because A is taking a direct dependency on C, and is an ancestor of C, the nearest wins rule applies and we will use C 2.0.
[[/images/cousinDependencies.png|alt=Cousin dependencies]]

**FIGURE 3 COUSIN DEPENDENCIES**

In Figure 3 both Package A and C depend on Package B. But C is not an ancestor of “B 1.0” so the nearest wins rule does not apply. Instead we use the minimum acceptable version. Which in this case is “B 2.0”.

**When deciding between multiple cousin dependencies, we use the lowest version that satisfies all version requirements.**

Today, because we are treating versions as minimums, that generally means highest wins. However, if version ranges are introduced in the future the algorithm will need to choose the best version that fits within the range constraints. Which could mean that the highest is not chosen or that the runtime throws due to irreconcilable range differences.

In Figure 4, below, we can see the dependency tree of an actual application. In this example the red nodes are dependencies that are eclipsed by dependencies of their ancestors. Eclipsed nodes could have the same version as the thing that eclipsed them.
[[/images/actualApplicationsDependencies.png|alt=Application dependencies]]

**FIGURE 4 ACTUAL APPLICATION**


This example is the same as the first that we described, the application is taking an explicit dependency on Msft.Bcl.Immutable: 1.1.20-beta, which is taking precedence over version 1.1.18-beta that the EntityFx package is using.