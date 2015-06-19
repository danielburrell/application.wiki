# Application
Application is a library which provides a set of standard application and configuration classes based on common usage patterns and in particular for use with the spring framework.

#Quickstart

##Maven
```xml
<dependency>
    <groupId>uk.co.solong</groupId>
    <artifactId>application</artifactId>
    <version>0.0.2</version>
</dependency>
```

##AutoSpringAnnotationContextApplication
The SpringApplication class enables you to start an application context by automatically searching for a @RootConfiguration annotated class. If there are multiple RootConfigurations present, you can set associate a name with each RootConfiguration, and pass this name as an arg.


##ExplicitSpringAnnotationContextApplication
The SpringAnnotationContextApplication works by being given the fully qualified name of the Root config as an explicit parameter to the application. The class must exist, or the application will fail.

# Developer Guide
The [developer guide](Developer-Guide) explains how to setup the developer environment and how to publish artifacts to the central repository.