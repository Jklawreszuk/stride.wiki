> Note : The instructions were tested on Arch Linux and Fedora. Debian based distributions seem to be missing a dependency that I could not find

Requirements:
- clang
- lld
- fedora: vulkan-validation-layers (for vulkan debugging)
- libassimp-dev / assimp-devel
- libc6 -> libld.so
- Runtime - Please read requirements from Docs Page : https://doc.stride3d.net/4.2/en/Manual/platforms/linux/setup-and-requirements.html
- ffmpeg installed


**0. Clone master branch and download git lfs assets:** 
```
git clone https://github.com/Jklawreszuk/stride.git
git lfs install
git lfs pull
```

**1. Add new nuget package source (local computer):**

```
dotnet nuget add source path-to-stride-source-code/bin/packages -n stride-local
```

**2. Build packages:**

Go to build folder and type following command: 

```
dotnet build Stride.sln /p:StridePlatforms=Linux /p:StrideGraphicsApis=OpenGL /p:EnableWindowsTargeting=true /p:StrideSkipUnitTests=true
```

This should build all the necessary packages that should be used when runing or building the game.

**3. Add packages you want to use (development versions are marked with the version 4.2.0.1)**


`<PackageReference Include="Stride.UI" Version="4.2.0.1" />`

**4. Also add StridePlatform property set to Linux**

`<StridePlatform>Linux</StridePlatform>`

**This property is important because it sets graphics api to `OpenGL` instead of `DirectX`**

If you want to set Graphics Api directly set also following property:

`<StrideGraphicsApi>Vulkan</StrideGraphicsApi>` or `<StrideGraphicsApi>OpenGL</StrideGraphicsApi>`
 
Done!

> Extra info: If you want to modify engine by yourself clear nuget packages by typing `dotnet nuget locals all --clear` and build again by doing step 2 :)

In case it doesn't work, you can directly run CompilerApp using vscode (just create launch.json and tasks.json and add the above properties) or PM me!