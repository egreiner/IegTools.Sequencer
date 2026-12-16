# Create NuGet package

dotnet pack .\src\IegTools.Sequencer\IegTools.Sequencer.csproj --configuration Release
dotnet pack .\src\IegTools.Sequencer\IegTools.Sequencer.csproj --include-symbols --configuration Release


# Push all created packages to local folder

https://docs.microsoft.com/en-us/nuget/reference/cli-reference/cli-ref-init 

d:\nuget\nuget.exe init .\src\IegTools.Sequencer\bin\Release D:\NuGet



# PUSHING

dotnet nuget push .\src\IegTools.Sequencer\*.nupkg -s https://api.nuget.org/v3/index.json -k < your NuGet API_KEY >



# VERSION

nuget help


# NuGet update

nuget update -self


