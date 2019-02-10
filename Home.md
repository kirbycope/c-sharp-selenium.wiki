## Setting Up the Config
The browserName and baseUrl of our tests comes from an App.config file we will now add into the project. This will be a config of the Test Suite and not the AutomationFramework as these setting will differ at the project level.

1. In Solution Explorer, right-click your the “TimothyCopeCom” solution and then select “Configuration Manager…”
1. In the “Active solution configuration” drop-down, select “New”
1. Name the configuration “PROD”, select “Debug” in the “Copy settings from” drop-down, and then select “OK”
1. Select “Close”
1. Right-click the “TimothyCopeCom” project and then select “Add” → “New Item…”
1. Select “Visual C#” → “Application Configuration File”
1. Select “Add”
1. Repeat Steps 5-7 to create “App.Prod.config”
1. Right-click the “TimothyCopeCom” project and then select “Unload Project”
1. Right-click the “TimothyCopeCom” project and then select “Edit TimothyCopeCom.csproj”
1. Before the closing tag of the first <PropertyGroup>, add <ProjectConfigFileName>App.Config</ProjectConfigFileName>
1. Find “None”
1. Modify the App.Prod.config to include <DependentUpon>App.Config</DependentUpon>
1. Before the closing </Project> tag add the following code:
````xml
<UsingTask TaskName="TransformXml" AssemblyFile="$(MSBuildExtensionsPath)\Microsoft\VisualStudio\v$(VisualStudioVersion)\Web\Microsoft.Web.Publishing.Tasks.dll" />
<Target Name="AfterCompile" Condition="exists('App.$(Configuration).config')">
  <TransformXml Source="app.config" Destination="$(IntermediateOutputPath)$(TargetFileName).config" Transform="app.$(Configuration).config" /> 
  <ItemGroup>
    <AppConfigWithTargetPath Remove="app.config" />
    <AppConfigWithTargetPath Include="$(IntermediateOutputPath)$(TargetFileName).config">
      <TargetPath>$(TargetFileName).config</TargetPath>
    </AppConfigWithTargetPath>
  </ItemGroup>
</Target>
````
1. Close the TimothyCopeCom.csproj tab
1. Right-click the “TimothyCopeCom” project and then select “Reload Project”
   1. If you get an error, then try clicking “Build”.
1. In Solution Explorer, open “App.Config”
1. Replace the content with the following code:
````xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="browsers" value="chrome"/>
    <add key="url" value=""/>
  </appSettings>
</configuration>
````
1. Close the App.config tab
1. In Solution Explorer, open “App.Prod.Config”
1. Replace the content with the following code:
````xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <appSettings>
    <add key="url" xdt:Transform="Remove" xdt:Locator="Match(key)"/>
    <add key="url" value="http://timothycope.com" xdt:Transform="Insert"/>
  </appSettings>
</configuration>
````
1. Close the App.Prod.config tab

## Running the Tests
You can use Visual Studio’s Test Explorer or NUnit2’s GUI (v3 is still in development as of this guide’s publication date) to execute tests. In this guide, we will use VS Test Explorer.
1. Select “Test” → “Windows” → “Test Explorer”
1. Select “Build” → “Build Solution” (Make sure the “PROD” config is used)
1. Select “Run All”
1. After the test executes, the results will be displayed
   1. If you use System.Console.WriteLine() or an exception is thrown, there will be an “Output” link.

## Adding Grid
> Selenium-Grid allows you run your tests on different machines against different browsers in parallel. That is, running multiple tests at the same time against different machines running different browsers and operating systems. Essentially, Selenium-Grid support distributed test execution. It allows for running your tests in a distributed test execution environment.
<br>http://www.seleniumhq.org/docs/07_selenium_grid.jsp#what-is-selenium-grid

### Using Grid in Code
1. In Visual Studio, open the project
1. Open TestBase.cs
   1.   Comment out the line that says driver = new ChromeDriver();
1. Below that, paste in the following code:
````cshrap
Uri hub = new Uri("http://localhost:4444/wd/hub");
DesiredCapabilities capabilities = DesiredCapabilities.Chrome();
driver = new RemoteWebDriver(hub, capabilities);
````
1. Fix the missing assembly reference
1. Save your work and close the TestBase.cs tab
1. In Test Explorer, select Run All
   1. If everything was setup correctly, your test should pass