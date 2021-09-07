# Introduction
In my occupation as cryptanalyst and applied mathematician, developing program applications is an in-hand tool for solving more complex tasks. So it’s a good idea (not only in my job) to have a “toolkit” of implemented abstractions to use them as a language of problem solvation.

In case of developing applications that make use of some remote resources, such abstractions look like one-line methods or get-property calls. Suppose the application supplies it’s user with his bank account state. In terms of our hypothetical abstraction it may look just like obtaining a property value.

But life is more complex. In most cases the application developer is forced to implement an additional program layer (i.e. utility library) that transforms the higher level semantic quarries into a form used by API or communication framework.

The main advantage of the proposed tool is the opportunity to omit unreasonable additional efforts and/or layers while developing the client applications (as well server ones) and use the semantic abstractions of remote resources in natural for C# and other CLI languages form: interface definitions and implementations. 

For application developer it looks as follows.

- Define an ordinary interface

`    public interface IService : INetService { }`

and declare its implementation

`public class Service : NetService, IService { }`

in separate assemblies (with nearly no restrictions and few unobtrusive rules and conventions).

- Add the copy of “interface” assembly as a dependency to client project and store (they are loaded dynamically) both assemblies on the server side.

- In client application do following steps:

`SvcClient.Servers["server"] = new SvcServerInfo(rsaPublicKey, ipAddress, port);`

`SvcClient client = new SvcClient("server", "username", passwordHash-or-rsaPrivateKey);`

`IService proxy = client.GetProxy<IService>();`

- In an application, that hosts the SvcServer instance (Windows service, Linux daemon etc.) the code looks as follows:

            // Initializing server
            var server = new SvcServer(serverRsa)
            {
                // List of assemblies with implementations to load.
                Assemblies = new string[] { "SampleService.dll" },
                // Users list. We add three users
                Users = new SvcUser[]
                {
                    // Anonimous user
                    new SvcUser(),
                    // User with "strong" authentication.
                    // The additional level of authentication is just a bonus.
                    // The main purpose is usage of “shared-secret” based encryption 
                    new SvcUser("User1", User1Public),
                    // User with "password" authentication
                    new SvcUser("User2", User2PasswordHash),
                },
            };

            // Start server
            server.Start(serverEndPoint);



Most briefly, the tool allows utilizing the remote interface implementations as if they were dynamically loaded local plugins.  
# Restrictions and conventions
The only legal syntactic construction in the interface declaration which is not supported (and wouldn’t be in the nearest future), is generic methods declaration. So we may declare:

    public interface IService<T> : INetService
    {
        T Method();
    }

But may not declare:

    public interface IService : INetService
    {
        T Method<T>();
    }

**There are two additional conventions due to the need of data transmission.**
 
- The first is that all parameters and return values types (for interface and delegate types see below) must be either `[Serializable]` or an appropriate implementation of `ISerializationSurrogate` interface must be defined. Search of surrogate definitions is made by `SvcFormatter` static class constructor and all found implementations are added to `SurrogateSelector`. If for some reason an assembly with surrogate implementation has not been loaded before search is done, the surrogate may be added explicitly with `SvcFormatter.AddSurrogate` method (see open source `SvcFormatter` and sample `XmlDocumentSurrogate` implementations).

- The second convention concerns with passing class objects as parameter values in case when calling method changes the object’s state. Unlike “local” methods, the “remote” methods obtain copies but not the original objects. So we have explicitly mark parameters with `ref` keyword to obtain back the object’s resulting state.

**The interface and delegate types** are treated in special manner. If returned as return value or `out` parameter value, they become the remote resources as the original interfaces are. **Note**, that after the client-server connection is established, the channel features are symmetric. So client may pass its interface or delegate as a parameter value allowing the server code to utilize the interface or delegate in ordinary manner.
 
**Exceptions** (if any) thrown by remote code are cached, serialized, transmitted and thrown as a result of `interface` method or `delegate` call. 

**At the end of paragraph** just few words about `INetService` interface and `NetService` abstract class. The first one is used to distinguish “interfaces of interest” from others that may be implemented by classes. The second serves as a “search pattern”. In addition the `INetService` interface derives from `IDisposable` and `NetService` implements IDisposable interface and defines `protected virtual void Dispose(bool disposing)` method. In future versions (I hope) these interface and base class would declare and implement some common features like `ToString()` method that returns interface documentation.

# Session context
A separate session is created with every call to `SvcClient` constructor. The constructor does not throw exceptions (see `NetServicesTest` application).

All the server objects (interface implementation instances etc.) “exist” in corresponding “session context” and are destroyed when connection is broken. It’s a good idea to explicitly dispose `SvcClient` object after its usage to free server resources.

The “session context” implementation is multithreaded and fully asynchronous. The client application interface calls are blocking (just waiting with `WaitHandle.WaitOne()` method for asynchronous response arrival). The client application developer may use `Task.Run` method to make calls non-blocking. There is no sense to apply any additional efforts on the server side as the calls to implementation methods are executed in separate threads.

On session creation the corresponding server objects are created (taking into account the user’s access permeations) as follows.
- If a public constructor with no parameters exists, the implementation class instance is created. Such instances (singletons) are ready-to-use and exist during connection lifetime. Calling `Dispose()` method for such instances is not an error and has no effect. The thread safety of singletons is the developer’s responsibility.
- Otherwise the framework searches for pairs of an interface method with return type that equals the interface type and a constructor (public or not) with matching signature. A call to such method invokes the constructor (not a method as there is no instance) and an instance is created. Such instances are unique as well as other ones created with calls that return interface references (naturally in case when implementations do not return `this` but create new instances). Its good idea to dispose non-singleton instances after usage.
- If a class implements more than one `INetService` interface (even if interfaces derive in hierarchical order), separate implementation instances (with separate access rules) are created for each one.
- In case of generic interface declaration, the implementation types are created on demand and then instances are created as described above.

# Security
Security system is based on implementation of two independent algorithms
- authentication, key agreement and encryption
- and services access control

The first one makes use of .NET `RsaCryptoServiceProvider`, `RandomNumberGenerator` and custom implementation of RC4 stream cipher. A shared-secret technology is used for one of authentication types.

Authentication and key agreement process is implemented as single request/response data exchange. The algorithm was inspired with my own cryptanalytic experience and Kerberos base cryptographic ideas (not implementation). The best way of making cryptanalytic conclusions about the algorithm is inspecting the source code of `SvcClient` constructor and `SvcServer.AcceptConnection` method.

The services access granting algorithm is based on “authentication type” and “roles” abstractions (see source code for details). If user attempts to access services for which assess is not granted an `UnauthorizedAccessException` is thrown.

Note! Access check is made only once on session creation. If `interface` reference is returned as return value or `out` parameter value no access check is made. The developer may use `Thread.CurrentPrincipal` property and interface type `SvcAccessAttribute` value to implement access granting algorithm of his own.

# Product testing and purchasing
The package available on nugget.org is a demo one. The only (but significant) difference between demo and full versions is that in the first one the server accepts only one connection at a time. Some efforts have been made to withstand the attempts to omit the restriction.
