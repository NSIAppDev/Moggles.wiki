## Other clients

The traditional use of the Moggles Server/Client interface is for C# programs, where the consumption is handled by the NuGet package, and Feature Flags are implemented by class objects.  [[Front-end JS frameworks|https://github.com/NSIAppDev/Moggles/wiki/Client-Get-All-Feature-Toggles]] are best servers by the C# project acting as a proxy.

However, due to the fact that the Server exposes the values through an API endpoint, serving JSON, it is possible to implement other client interfaces.