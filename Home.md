Application is a library which provides a set of standard application and configuration classes based on common usage patterns and in particular for use with the spring framework.

#Quickstart

##Maven
```xml
<dependency>
    <groupId>uk.co.solong</groupId>
    <artifactId>application</artifactId>
    <version>0.0.5</version>
</dependency>
```

##AutoSpringAnnotationContextApplication
The AutoSpringAnnotationContextApplication class enables you to start an application context by automatically searching for a @RootConfiguration annotated class.

####Single RootConfiguration Example
Create your standard SpringConfig class and add @RootConfiguration in addition to the regular spring @Configuration annotation.
```java
@Import({ PropertyPlaceholderConfig.class, ... })
@Configuration
@RootConfiguration
public class Config {

}
```

Then when you use the assembly plugin, simply provide AutoSpringAnnotationContextApplication as the main class. No need to pass the name of the RootConfiguration. This is useful since pom files are often overlooked when making refactoring changes such as package moves or renaming classes.

```xml
<programs>
   <program>
      <mainClass>uk.co.solong.application.main.AutoSpringAnnotationContextApplication</mainClass>
      <id>start</id>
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

####Multiple RootConfiguration Example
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



##ExplicitSpringAnnotationContextApplication
The SpringAnnotationContextApplication works by being given the fully qualified name of the Root config as an explicit parameter to the application. The class must exist, or the application will fail.

# Developer Guide
The [developer guide](Developer-Guide) explains how to setup the developer environment and how to publish artifacts to the central repository.