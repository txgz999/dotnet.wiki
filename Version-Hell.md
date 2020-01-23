### Single .NET Runtime
Can a web application project targeting .NET framework 4 reference a class library targeting .NET 2.0? Yes, but when the web application runs, that class library code is running on .NET framework 4.
> An app can control the version of the . NET Framework on which it runs, but a component can't. Components and class libraries are loaded in the context of a particular app, and that's why they automatically run on the version of the . NET Framework that the app runs on.

See https://docs.microsoft.com/en-us/dotnet/framework/migration-guide/version-compatibility. I guess the reason behind this phenomena is .NET framework is backward compatible.

But the opposite direction, a web application project targeting .NET framework 2.0 references a class library targeting .NET 4, is not possible. Got compilation error:
> The primary reference "D:\Notes\VersionTest200121\ClassLibrary1\bin\Debug\ClassLibrary1.dll" could not be resolved because it was built against the ".NETFramework,Version=v4.0" framework. This is a higher version than the currently targeted framework ".NETFramework,Version=v2.0". 

If we manually copy the class library dll to the bin folder of the web application, we would still get a runtime error:
> Could not load file or assembly 'ClassLibrary1' or one of its dependencies. This assembly is built by a runtime newer than the currently loaded runtime and cannot be loaded.  

### BindingRedirect
Say we have a web application project that references a class library project, and these two projects reference different versions of log4net. Do we need both versions at runtime, or can we use both versions?

That depends on if we can find exact matched versions of log4net in GAC or in the local bin folder (remember if GAC and local contains the same version, the one in GAC takes precedence.) If both are found in GAC, or one found in GAC and the other found in local, both would be used. In all other situations, only one version would be used, and that version can be different to either of the versions referenced. and we need to configure to make that happens. When we publish a web application, only one version of log4net would be copied to the bin folder (since both have the same name), and it seems to me that the one referenced by the application project is copied. Therefore only one can be used (unless we put them in separate sub-folders, and choose the proper one in AssemblyResolve). The build would succeed with the following message in the Output window:
> C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\MSBuild\15.0\Bin\Microsoft.Common.CurrentVersion.targets(2110,5): warning MSB3277: Found conflicts between different versions of "log4net" that could not be resolved.  These reference conflicts are listed in the build log when log verbosity is set to detailed. 

At runtime, we get error like the following
> System.IO.FileLoadException: Could not load file or assembly 'log4net, Version=2.0.8.0, Culture=neutral, PublicKeyToken=669e0ddf0bb1aa2a' or one of its dependencies. The located assembly's manifest definition does not match the assembly reference. (Exception from HRESULT: 0x80131040) 

where 2.0.8.0 is the version of dll referenced by the class assembly, that is not a surprise because it is not copied to the destination's bin folder.

We can force the web application code and the class library code to use the single version of log4net at runtime by using the bindingRedirect, set in the application's configuration file:
```xml
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="log4net" publicKeyToken="669e0ddf0bb1aa2a" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-3.0.0.0" newVersion="1.2.11.0" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
```
That single version of log4net, specified in the ‘newVersion‘ attribute can be in GAC or in the local folder.

bindingRedirect works only for assemblies with the same name and PublicKeyToken. .log4net 1.2.11 and 2.0.8 have the same PublicKeyToken, but 1.2.9 and below have a different PublicKeyToken. 1.2.10 has two versions, one use the new PublicKeyToken value and the other uses the old value.

Find the PublicKeyToken for an assembly:
```
sn -T <assemblyName>
```

* [how do I work around log4net keeping changing publickeytoken](https://stackoverflow.com/questions/8743992/how-do-i-work-around-log4net-keeping-changing-publickeytoken)
* [.Net Assembly Binding Redirect with Differing Public Key Tokens](https://stackoverflow.com/questions/2191296/net-assembly-binding-redirect-with-differing-public-key-tokens)
* [Can dependentAssembly work with change to publicKeyToken?](https://social.msdn.microsoft.com/Forums/vstudio/en-US/9b9a1388-fdb7-413b-af2e-9676ba3b4760/can-dependentassembly-work-with-change-to-publickeytoken) (security is the reason: we don't want third-party to provide substitute)
* [.NET assembly loading priorities](https://stackoverflow.com/questions/1606273/net-assembly-loading-priorities) (Assembly in GAC takes precedence over local assembly)
* [How to resolve .NET reference and NuGet package version conflicts](https://michaelscodingspot.com/how-to-resolve-net-reference-and-nuget-package-version-conflicts/)
* [Can a class library have an App.config file?](https://stackoverflow.com/questions/4817051/can-a-class-library-have-an-app-config-file)
* [How the assembly version matching works exactly?](https://stackoverflow.com/questions/15910188/how-the-assembly-version-matching-works-exactly) (by default, match means version has to be exact the same, including the revision number)

### Two Versions of Assemblies
Often one assembly exists twice on the file system. One in GAC, the other in an "installation" folder. For example, System.Web.dll is in both
* GAC: C:\WINDOWS\assembly\GAC_32\System.Web\2.0.0.0__b03f5f7f11d50a3a
* Installation: C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319

Why do we need two files? That is because we need the file in GAC at runtime. At runtime, the executable can find a referenced assembly from either a local path (say in the same folder as the executable) or in GAC. If you put an assembly in GAC, then it can be used by many executables together. But we need another file for compilation of the executable, where we need to get the meta information (e.g. all the method signature) of the referenced assembly.

Does these two files need to be the same? Sometimes these two files are the same. For example, the System.Web.dll mentioned above seems are the same since both are about 5MB. But they do not have to be the same. Strictly speaking, the one used for compilation purpose needs to contain meta data only. Foe example, System.ServiceModel.Web.dll exists in both
* C:\WINDOWS\assembly\GAC_MSIL\System.ServiceModel.Web\3.5.0.0__31bf3856ad364e35
* C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0

The first one is about 400KB, where the second is only about 100KB and does not contain MSIL code (see http://www.red-gate.com/messageboard/viewtopic.php?t=10935.)

.NET Reflector allows you to open assemblies in GAC by selecting from menubar File-> Open Cache.
