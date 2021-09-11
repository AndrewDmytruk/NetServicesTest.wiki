# Introduction
In my occupation as a cryptanalyst and applied mathematician, developing program applications is an in-hand tool for solving professional tasks. So it’s a good idea (not only in my job) to have a “toolkit” of implemented abstractions to use them as a language of problem solvation.

In case of developing applications that make use of some remote resources, such abstractions may look like one-line methods or get-property calls. Suppose the application supplies it’s user with his bank account state. In terms of our hypothetical abstraction it looks like obtaining a property value. Some changes in the account state - events etc.

But life is more complex (have a look at [my bank's API](https://api.privatbank.ua/#p24/orders)). In most cases the application developer is forced to implement an additional program layer (i.e. utility library) that transforms the higher level semantic quarries into a form used by API or communication framework.

The main advantage of the proposed tool is the opportunity to omit unreasonable additional efforts and/or layers while developing the client applications (as well server ones) and use the semantic abstractions of remote resources in natural for C# and other CLI languages form: interface definitions and implementations. 

For application developer it looks as follows.

- Define an ordinary interface

`    public interface IService : INetService { }`

and declare its implementation

`public class Service : NetService, IService { }`

in separate assemblies (with nearly no restrictions and few unobtrusive rules and conventions).

- Add the copy of “interface” assembly as a dependency to client project and store both assemblies (they are loaded dynamically) on the server side.

- In client application do following steps:

`SvcClient.Servers["server"] = new SvcServerInfo(rsaPublicKey, ipAddress, port);`

`SvcClient client = new SvcClient("server", "username", passwordHash-or-rsaPrivateKey);`

`IService proxy = client.GetProxy<IService>();`

- In an application, that hosts the `SvcServer` instance (Windows service, Linux daemon etc.) the code looks as follows:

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
                    // and “shared-secret” based data encryption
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
 
- **The first** is that all parameters and return values types (for interface and delegate types see the next paragraph) must be either `[Serializable]` or an appropriate implementation of `ISerializationSurrogate` interface must be defined. Search of surrogate definitions is made by `SvcFormatter` static class constructor and all found implementations are added to `SurrogateSelector`. If for some reason an assembly with surrogate implementation has not been loaded before search is done, the surrogate may be added explicitly with `SvcFormatter.AddSurrogate` method (see open source `SvcFormatter` and sample `XmlDocumentSurrogate` implementations).

- **The second** convention concerns with passing class objects as parameter values in case when calling method changes the object’s state. Unlike “local” methods, the “remote” methods obtain copies but not the original objects. So we have explicitly mark parameters with `ref` keyword to obtain back the object’s resulting state.

**Exceptions** (if any) thrown by remote code are cached, serialized, transmitted and thrown as a result of `interface` method or `delegate` call. 

**At the end of paragraph** just few words about `INetService` interface and `NetService` abstract class. The first one is used to distinguish “interfaces of interest” from others that may be implemented by classes. The second serves as a “search pattern”. In addition the `INetService` interface derives from `IDisposable` and `NetService` implements `IDisposable` interface and defines `protected virtual void Dispose(bool disposing)` method. In future versions (I hope) these interface and base class would declare and implement some common features like `ToString()` method that returns interface documentation.

# Famework usage
A separate session is created with every call to `SvcClient` constructor. The constructor does not throw exceptions. Examine `ConnectionException` property to be sure the connection and authentication are successful. Otherwise the exception is thrown at the first call to `GetProxy<>` method.

The main feature of the framework is providing a mechanism for both sides to “export” `interface` references and  static or instance methods references (delegates) as return values,  parameter values and `out` parameter's values enabling the remote side to use these references in .NET ordinary manner. The implementations of predefined `INetService` interfaces serve as “start points” for further communication. 

On session creation the server objects are created (taking into account the user’s access permeations) as follows.
- If an implementation class has a public constructor with no parameters the instance is created. Such instances (singletons) are ready-to-use and exist during connection lifetime. Calling `Dispose()` method for such instances is not an error and has no effect. The thread safety of singletons is the developer’s responsibility.
- Otherwise the framework searches for pairs of an interface method with return type that equals the interface type and a constructor (public or not) with matching signature. A call to such method invokes the constructor (not method as there is no instance) and a “dynamic” (see below) instance is created. 
- If a class implements more than one `INetService` interface (even if interfaces derive in hierarchical order), separate implementation instances (with separate access rules) are created for each one.
- In case of generic interface declaration, the implementation types are created on demand and then instances are created as described above.

At this point any difference between `INetService` interfaces and any others exported by any side, as well as the difference between client and server roles vanishes.

It's obvious that transparent usage of exported interface references and methods references (delegates) is an illusion achieved by dynamic creation of appropriate internal objects. All these objects “exist” in “session context”. So when `SvcClient` object is disposed or client application exits all server resources are freed.

Session resources may be freed explicitly by disposing corresponding references. First of all a good idea is to dispose “dynamic” `INetService` references. In this case all the resources occupied as a result of their usage are freed implicitly.

Any reference may be disposed explicitly (together with resources created with its usage). If interface is not derived from `IDisposable` we may cast the object to `IDisposable` with `as` operator. To cast delegates the `Delegate.AsIDisposable()` extension method is used.

And vice versa, we may use `void SvcClient.Pinn(object toPinn)` static method to bind any reference object to session context and prevent its implicit disposal.

For better understanding of opportunities provided by framework examine the test samples.
# Security
Security system is based on implementation of two independent algorithms
- authentication, key agreement and encryption
- and services access control

The first one makes use of .NET `RsaCryptoServiceProvider`, `RandomNumberGenerator`  and custom implementation of `RC4` stream cipher. Hashes are calculated with `MD5` algorithm. String hashes use `utf-8` encoding. Authentication and key agreement process is implemented as a single request/response data exchange.
 
Two authentication types may be used: password authentication (anonymous user may be added explicitly) and authentication with user’s asymmetric key. In first case the transferred data security fully depends on secrecy of parameters stored on server side. In the second case data may be decrypted only if both (server’s and user’s) private keys are available (compromised).

Security of secret parameters is not the responsibility of the framework. But the framework does its best to provide impossibility of unauthorized decrypting of transferred data even in case when some part of secret parameters is compromised.

Note!  On the server side the user’s password hashes (unlike public key blobs) must be kept in secret. For systems in which the number of users does not imply the creation of a database the `SvcServer` class provides `ExportUsers` method which creates an encrypted container with user’s personal data and `ImportUsers` method which decrypts container data and loads user’s list (see source code).

The algorithm was inspired with my own cryptanalytic experience and Kerberos base cryptographic ideas (not implementation). 
The best way of making cryptanalytic conclusions about the algorithm is inspecting the source code of `SvcClient` constructor and `SvcServer.AcceptConnection` method.

The services access granting algorithm is based on “authentication type” and “roles” abstractions (see implementation of `SvcServer.CreateServices()` method for details). If user attempts to access services for which assess is not granted an `UnauthorizedAccessException` is thrown.

Note! Access check is made only once on session creation. If `interface` reference is returned as return value or `out` parameter value no access check is made. The developer may use `Thread.CurrentPrincipal` property and interface type `SvcAccessAttribute` value to implement access granting algorithm of his own.

# Product testing and purchasing
The `NetServicesFramework` package version available on [nuget.org](https://www.nuget.org/packages/NetServicesFramework/1.0.0) is a demo one. The only (but significant) difference between demo and full versions is that in the first one the server accepts only one connection at a time. Some efforts have been made to withstand the attempts to omit the restriction.

The repository contains the test solution with four projects:
- `ISampleService` – sample interfaces definitions
- `SampleService` – interfaces implementations
- `NetServicesTest` – a well-commented console application that demonstrates the framework usage
- `NetServices.OpenSource` – an open source part of the package project.

Currently the package targets .NET 4.8 and 5.0. It  has been tested with Windows 10 and Linux Debian 10 platforms.

The paid full version will be available soon on GitHub Marketplace. 
