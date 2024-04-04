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

Simply build the Stride.Core.AssemblyProcessor (stride/sources/core/Stride.Core.AssemblyProcessor) then the Stride.Engine (stride/sources/engine/Stride.Engine) and Stride.Core.Assets.CompilerApp (stride/sources/assets/Stride.Core.Assets.CompilerApp) packages.

`dotnet build -p:StridePlatforms=Linux -p:StrideGraphicsApis=Vulkan`

This should build all the necessary packages that should be used when runing or building the game.

3. Add packages you want to use (development versions are marked with the version 4.2.0.1)

`<PackageReference Include="Stride.UI" Version="4.2.0.1" />`

Done!

In case it doesnt work you can directly run CompilerApp using vscode (just create launch.json and tasks.json and add the above properties) or PM me!

> Note : Some samples are using Microsoft fonts, so make sure to install them on your distro (example: https://wiki.archlinux.org/title/Microsoft_fonts)