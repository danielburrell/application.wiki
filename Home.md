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
We recommend you use the AutoSpringAnnotationContextApplication class to enable you to start an application context by automatically searching for a @RootConfiguration annotated class.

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

That's it! Nothing more to do!

####Advanced examples
More advanced examples (including handling multiple RootConfiguration classes in the same library/classpath can be found on [this advanced example page](Advanced Examples)

---

##SpringExplicitAnnotationContextApplication 
The SpringExplicitAnnotationContextApplication starts an application when given the fully qualified name of the Root configuration class as an explicit arg parameter. The class must exist, or the application will fail.

In the example below, the class com.company.config.Config is explicitly passed as a commandline argument in the maven assembler plugin.

```java
package com.company.config;

@Import({ PropertyPlaceholderConfig.class, ... })
@Configuration
public class Config {

}
```

```xml
<programs>
    <program>
        <mainClass>uk.co.solong.application.main.AutoSpringAnnotationContextApplication</mainClass>
        <id>start</id>
        <commandLineArguments>
            <commandLineArgument>com.company.config.Config</commandLineArgument>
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

---

# Developer Guide
The [developer guide](Developer-Guide) explains how to setup the developer environment and how to publish artifacts to the central repository.