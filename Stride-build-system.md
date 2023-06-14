If we want to build the Stride engine properly, we need to open VisualStudio 2022.
We can also build the project using msbuid commands:

```cmd
msbuild /t:Restore Stride.sln
```
`Stride.build`:
```xml
  <Target Name="Restore">
    <CallTarget Targets="RestoreInternal" />
  </Target>
```
Here an important note: `msbuild` command builds the project with the **.NET Framework** version.

## List of targets in the `Stride.build` file:

- Restore - restores all Stride3d projects.
- Build - restores and build the project. The result of the build are nuget packages in the main folder of the project -> `packages/bin`.
- Help - displays help (not implemented). This is the default target of the Stride.build file. However, we can call it with the /t flag :
```cmd
msbuild /t:Help stride.build
```
- VSIXPlugin - builds a plugin for VisualStudio : 
```cmd
msbuild /t:VSIXPlugin stride.build
```
However, this option fails because the last step involves a package signature: 
```xml
   <Exec Command=`signClient sign -c `signappsettings.json'. --input "...`six.nupkg'" --name "Stride" --user "$(StrideSignUser)" --secret "$(StrideSignSecret.Replace("%", "%%"))" -f "signSignSignkgfilter.txt"' EchoOff="true" />
```
If you want you can remove this line in the stride.build file for testing.

---
- PrerequisitesInstaller - Creates an installer for the Stride3D engine. You need to install AdvancedInstaller 19.4, and then type the command : 

```cmd
msbuild /t:PrerequisitesInstaller /p:StrideSign=false stride.build
```
> _My note_ : I think we should replace AdvancedInstaller with something open source.

---
- Clean - removes the Bin folder in the root directory
- FullBuild - launches the target `Build`, `Package` and `VSIXPlugin`.
- FullBuild - runs the target `Build`, `Package` and `VSIXPlugin`

**package release example**:

```cmd
MSBuild.exe Stride.build -t:Package @resource_file.rsp /m /nr:false /p:StridePlatforms="Windows;Android;iOS;Linux;macOS" /p:StrideGraphicsApiDependentBuildAll=true /p:StrideEditorTargetFrameworks="net472;net5.0-windows" /p:StrideSign="true" /p:StrideSignUser="emailhere" /p:StrideSignSecret="**"
```

## Compilation engine in .NET

```pwsh
dotnet msbuild /t:Build Stride.sln
# or if Microsoft.Cpp.Default.props is not found
dotnet msbuild /t:Build /p:VCTargetsPath="{path_to_prop}" stride.build
```

This command will try to build the project in the latest net version. 
Unfortunately, it will fail due to lack of 100% compatibility with NetFramework msbuild.

Projects that still use net framework: 
- Todo