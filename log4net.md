### Setup
log4net requires some setup
* Debendra Dash, [How To Use Log4Net In MVC to Track Error](https://www.c-sharpcorner.com/UploadFile/33b051/how-to-use-log4net-in-mvc-to-track-error/)
* [Apache log4net™ Manual - Configuration](https://logging.apache.org/log4net/release/manual/configuration.html)

Steps
* install log4net package, e.g.
```
install-package log4net -version 2.0.8
```
* add configuration information in web.config for web applications and in application.config for console/windows applications:
```xml
  <configSections>
    <section name="log4net" type="log4net.Config.Log4NetConfigurationSectionHandler, log4net" />
  </configSections>

  <log4net debug="false">
    <appender name="LogFileAppender" type="log4net.Appender.FileAppender">
      <param name="File" value="C:\test\test.log" />
      <layout type="log4net.Layout.PatternLayout">
        <param name="ConversionPattern" value="%d [%t] %-5p %c %m%n%n" />
      </layout>
    </appender>
  </log4net>
```
* call configure in Application_Start in global.asax.cs for web applications and in Main for console/windows applications:
``` 
log4net.Config.XmlConfigurator.Configure(); 
```
Notice the first step is needed in every project that calls log4net. The second and third steps are necessary only for application projects (web application or console/windows application), they are not needed for class library projects.

Now we can use log4net in a class like the following:
```C#
public class Class1 {
    static log4net.ILog logger = log4net.LogManager.GetLogger(typeof(Class1));
        
    public static int Add(int a, int b) {
        logger.Info(string.Format("Add {0},{1}", a, b));
        return a + b;
    }
}
```

The log result looks like the following:
> 2020-01-21 11:11:50,970 [122] INFO  ClassLibrary1.Class1 Add 2,3 
