Assembly Neutral Interfaces allows an interface's identity to not be tied to its assembly. This allows an interface to be used as a contract, without requiring a shared binary asset at compile-time and run-time.

###Using Assembly Neutral Interfaces
To use Assembly Neutral Interfaces you just create an interface as normal, but add an Assembly Neutral attribute:
```csharp
[AssemblyNeutral]
public interface ILogger
{
    void Log(string message);
} 
```

If I defined the above interface in my library, and you defined the exact same interface in your app, then they will both unify to the same type and we will be able to exchange implementations of the interface.
This doesn’t attempt to solve the problem of versioning interfaces. In order for it to work the interfaces must be identical as well as have the assembly neutral attribute. 

###Rules and Restrictions
* The types must match exactly! We load the first type with a matching name, if they don't match expect chaos.
* You can't have an assembly neutral type that references another type in the assembly where it's defined, unless those types are also assembly neutral.
* They can reference types in reference assemblies. This means that the assembly neutral type can access anything the containing assembly is referencing. 
* You can embed any type, not just interfaces but it's best to stay away from anything that contains IL (like method bodies). Stick with interfaces, enums, classes with fields only, not properties.
* Assembly neutral types can be re-declared in source. This means you don't have to have an assembly reference to use the contract.
* You may reference a carrier assembly full of assembly neutral types. The compiler will explode them and only embed the ones you use.

The above rules are taken from a blog post by the developer describing how this feature is implemented in the runtime. If you want to read about that then the post is here: http://davidfowl.com/assembly-neutral-interfaces-implementation/

###Motivations for Assembly Neutral Interfaces
In ASP.NET vNext we want to build a more vibrant eco-system of open source packages and frameworks with the community participating in, and driving, the creation of common contracts and standards.
In order to achieve this we think that interfaces need to be able to be created by the community and adopted without taking binary references on the interfaces assembly.
Specifically we want to allow:
* Allow and encourage the creation and usage of agreed upon contracts for common patterns
* Allow contracts to form between components without a binary dependency
