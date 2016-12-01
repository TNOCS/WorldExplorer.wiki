# Lessons Learned

Developing for Unity is quite easy at start, but I ran into several issues while developing for Hololens. Some of them I will document here.

## Using external DLLs
([Source](http://stackoverflow.com/a/40074473/319711))
I ran into this issue when using MQTT in the Hololens, and I ended up creating two versions of the DLL.

Unity targets Mono, which requires the plugin to be a .NET platform DLL. However, Hololens supports Windows Universal applications, which requires the plugin to be a Universal Window platform (UWP) DLL. Therefore, it is impossible to use the same plugin for both Unity and Hololens. If it works for Unity, building for Hololens will fail.

The solution is to use two versions of the plugin; a .NET platform DLL and a UWP DLL. Both DLLs should have identical interfaces in order to allow for referencing classes, methods, etc from any of the two DLLs using the same code. In case the interface is not identical, you probably have to use pragmas to distinguish between them, e.g. 
```C#
#if NETFX_CORE
// Add the HoloLens DLL code
#else
// Add the Unity Editor DLL code
#endif
```

Assuming that you have created the two DLL files (x.dll) and (x.uwp.dll) with identical interfaces (i.e. namespace, public class names, etc), the solution should be as easy as the following:

- Create a Plugins folder under the Assets folder in your Unity project. This is not required, but the Plugins folder is a special folder in Unity, and guaranteed to be loaded with priority.
- Drag and drop the (x.dll) file into the Plugins folder and select it.
- From the Inspector window under Select platforms for plugin, make sure that only Editor' is checked.
- Create a subfolder named WSA under the Plugins folder.
- Drag and drop the (x.uwp.dll) file into the WSA folder and select it.
- From the Inspector window under Select platforms for plugin, make sure that only WSAPlayer is checked.
- Now, Unity will use x.dll when you run the project on your machine and use x.uwp.dll when you build your project for Hololens.

## Using .NET 4
Related to the previous issue, when adding your own code, it may be tempting to use .NET4 or higher features. Unfortunately, they suffer from the same issue as documented above. So for example extension methods cannot be used.

## Using unsafe code
In the HoloToolkit, e.g. the Sharing section, they use the unsafe keyword for certain methods. This will require you to add a special file inside that folder, called `smcs.rcp`, which just contains one line of text, `-unsafe`. This will compile your code using the `unsafe` option. See also [here](https://docs.unity3d.com/Manual/PlatformDependentCompilation.html).


