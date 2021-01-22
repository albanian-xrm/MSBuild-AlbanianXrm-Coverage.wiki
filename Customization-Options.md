The following options can be used to customize the Build Target (AlbanianXrm-Coverage).

The build target is run after the PostBuildEvent and you can override the `AlbanianXrm-Coverage-Enable` property to make it Equal the string True when you want the target to run. Default condition is: 
```xml
 <AlbanianXrm-Coverage-Enable
      Condition="$(AlbanianXrm-Coverage-Enable)=='' AND '$(Configuration)'=='Debug'"
      >True</AlbanianXrm-Coverage-Enable>
```