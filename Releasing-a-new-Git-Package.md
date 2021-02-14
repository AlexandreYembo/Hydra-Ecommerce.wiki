1- Check the .csproj if there are these informations:
Example
```
   <PackageId>Hydra.Core.MessageBus</PackageId>
    <Version>1.0.0</Version>
    <Authors>Alexandre Yembo</Authors>
    <Company>Hydra</Company>
    <PackageDescription>This package contain custom Message Bus</PackageDescription>
    <RepositoryUrl>https://github.com/AlexandreYembo/hydra-core</RepositoryUrl>

```

2- Inside your project run this command:

```dotnet pack --configuration Release```

3- then this command: 

```
dotnet nuget push "bin/Release/Hydra.Core.MessageBus.1.0.0.nupkg" --api-key "your Git access token" --source "https://nuget.pkg.github.com/youruser/index.json"
```
