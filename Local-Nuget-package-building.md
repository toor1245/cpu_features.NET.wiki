## Requirements
* CMake `>=3.8`
* C compiler ([Supported compilers](Local-Nuget-package-building#supported-compilers))
* dotnet (Supporting .Net Standard 1.1)

## Nuget Creation
### Build binaries
```cmd
cmake . -Bcmake-build-release -DCMAKE_BUILD_TYPE=Release
cmake --build "cpu_features.NET/cmake-build-release" --config=Release
```

### Place binaries
Copy Binary to `src/CpuFeaturesDotNet`

Binaries structure

https://docs.microsoft.com/en-us/dotnet/core/rid-catalog

`runtimes/${{ matrix.rid }}/native/` (i.e. `src/CpuFeaturesDotNet/runtimes/${{ matrix.rid }}/native/`)

### Configure C# project
In `src/CpuFeaturesDotNet/CpuFeaturesDotNet.csproj` should be placed configuration for each binary that is used
```xml
<ItemGroup>
  <Content Include="runtimes\win-x64\native\cpu_features_dotnet.x64.dll">
    <PackagePath>runtimes\win-x64\native\cpu_features_dotnet.x64.dll</PackagePath>
    <Pack>true</Pack>
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </Content>
</ItemGroup>
```

### Dotnet
```cmd
dotnet build "src/CpuFeaturesDotNet/CpuFeaturesDotNet.csproj" -c Release
dotnet pack -c Release -o out
```
### Get nuget package
Your nuget package will be located in `out` folder.


## Supported compilers
- MSVC
- GCC
- CLang