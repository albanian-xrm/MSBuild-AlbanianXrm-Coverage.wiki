The following options can be used to customize the Build Target (AlbanianXrm-Coverage).

The build target is run after the PostBuildEvent and you can override the `AlbanianXrm-Coverage-Enable` property to make it Equal the string True when you want the target to run. Default condition is: 
```xml
 <AlbanianXrm-Coverage-Enable
      Condition="$(AlbanianXrm-Coverage-Enable)=='' AND '$(Configuration)'=='Debug'"
      >True</AlbanianXrm-Coverage-Enable>
```

The versions of the dependencies can be overridden using the following properties: `AlbanianXrm-Coverage-OpenCoverVersion`, `AlbanianXrm-Coverage-ReportGeneratorVersion`, `AlbanianXrm-Coverage-XUnitVersion`. Default properties are as follows:
```xml
<AlbanianXrm-Coverage-OpenCoverVersion
      Condition="'$(AlbanianXrm-Coverage-OpenCoverVersion)'==''"
      >4.7.922</AlbanianXrm-Coverage-OpenCoverVersion>
    <AlbanianXrm-Coverage-ReportGeneratorVersion
      Condition="'$(AlbanianXrm-Coverage-ReportGeneratorVersion)'==''"
      >4.8.4</AlbanianXrm-Coverage-ReportGeneratorVersion>
    <AlbanianXrm-Coverage-XUnitVersion
      Condition="'$(AlbanianXrm-Coverage-XUnitVersion)'==''"
      >2.4.1</AlbanianXrm-Coverage-XUnitVersion>
```
