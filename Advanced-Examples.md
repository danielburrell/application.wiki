This page outlines some of the more advanced scenarios that don't quite fit onto a quick-start page.
##Multiple RootConfiguration Example
Sometimes if your project houses more than one application, there can be multiple (exclusive) RootConfigurations in the same library. If this is the case, you can associate a name with each RootConfiguration.

```java
@Import({ PropertyPlaceholderConfig.class, ... })
@Configuration
@RootConfiguration(name="appConfig1")
public class ConfigA {

}
```

```java
@Import({ PropertyPlaceholderConfig.class, ... })
@Configuration
@RootConfiguration(name="appConfig2")
public class ConfigB {

}
```

Then in your pom.xml you can provide the name as a commandLineArgument. This is useful since the name can be a short friendly name, independent of any package name space or classname.

```xml
<programs>
    <program>
        <mainClass>uk.co.solong.application.main.AutoSpringAnnotationContextApplication</mainClass>
        <id>start</id>
        <commandLineArguments>
            <commandLineArgument>appConfig1</commandLineArgument>
        </commandLineArguments>
        <jvmSettings>
            <initialMemorySize>20m</initialMemorySize>
            <maxMemorySize>256m</maxMemorySize>
            <maxStackSize>128m</maxStackSize>
            <systemProperties>
                <systemProperty>logback.configurationFile=logback-prod.xml</systemProperty>
                <systemProperty>APP_ENV=prod</systemProperty>
            </systemProperties>
        </jvmSettings>
    </program>
</programs>
```
