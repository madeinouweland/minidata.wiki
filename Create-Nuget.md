- open a prompt, shell, console at the class library project folder

```
c:\...\minidata\minidata
```

## Create spec file

- type

```
nuget spec
```

minidata.spec will be created

```
<?xml version="1.0"?>
<package >
  <metadata>
    <id>ABC.MiniData</id>
    <version>0.9</version>
    <title>MiniData</title>
    <authors>Loek van den Ouweland</authors>
    <owners>All of us</owners>
    <licenseUrl>http://LICENSE_URL_HERE_OR_DELETE_THIS_LINE</licenseUrl>
    <projectUrl>http://PROJECT_URL_HERE_OR_DELETE_THIS_LINE</projectUrl>
    <iconUrl>http://ICON_URL_HERE_OR_DELETE_THIS_LINE</iconUrl>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <description>Store entities in your UWP as text files</description>
    <releaseNotes>Initial</releaseNotes>
    <copyright>Copyright 2016</copyright>
    <tags>Database Text UWP Serialize</tags>
  </metadata>
</package>
```

## Create NuGet package

- type

```
nuget pack minidata.nuspec
```

ABC.MiniData.0.9.nupkg has been created

## Test package

- copy or move ABC.MiniData.0.9.nupkg to c:\nuget\ABC.MiniData.0.9.nupkg
- open visual studio, options, NuGet package manager, Package sources
- press the + button
- select new entry (Package source)
- press the ... button (bottom screen)
- choose `C:\nuget`
- click OK




