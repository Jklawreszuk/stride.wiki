Requirements:
- clang
- lld
- fedora: vulkan-validation-layers (for vulkan debugging)
- libassimp-dev / assimp-devel
- libc6 -> libld.so
- (https://doc.stride3d.net/4.0/en/Manual/platforms/linux/setup-and-requirements.html)
- ffmpeg installed

0. Clone my repostiory and checkout to `linux-runtime` branch
> NOTE: My branch is dedicated for linux developers - currently is not compatible with windows or might work incorrectly

then : 
```
git lfs install
git lfs pull
```

1. Add new nuget package source (local computer):

`dotnet nuget add source path-to-stride-source-code/bin/packages -n stride-local`

2. Build packages:

Go to build folder and type following command: 

`dotnet build Stride.build /t:BuildLinux`

This should build all the necessary packages that should be used when runing or building the game.

3. Add packages you want to use (development versions are marked with the version 4.2.0.1)

`<PackageReference Include="Stride.UI" Version="4.2.0.1" />`

Done!

In case it doesnt work you can directly run CompilerApp using vscode (just create launch.json and tasks.json and add the above properties) or PM me!