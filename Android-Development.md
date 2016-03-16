## General Remarks

Checklist for developing for Android with Unity (assuming 64-bit Windows development machine):
 1. Unity 3D
 2. Android SDK / Java SDK (JDK)
 3. An Android emulator
 4. An Android device or two / their associated drivers
 5. Unity Remote

Based on my research (see links below), we should either be using the Genymotion emulator (made for Android developers) or Visual Studio's Android emulator.  Since I HIGHLY recommend that we do all coding in Visual Studio, the latter seems most appropriate.  Also, I was able to find a nice helpful video for using that one with Unity, but none for Genymotion. In addition, the VS emulator appears to have some extra, awesome features like webcam emulation, simulation of 3D orientation and GPS location, etc.  Lastly, anytime that the game is stable enough for a build, we should also test it out on a physical device, using the Unity Remote app.  The more screen sizes and API levels we physically test, the better.

The most annoying part of this setup, so far, has been the Visual Studio Emulator for Android, unfortunately.  The **official** system requirements for it can be found [here](https://msdn.microsoft.com/en-us/library/mt228280.aspx), but in a nutshell:
 * Windows 8 or higher, 64 bit, Pro (this part got me, make sure you're using pro!)
 * 6GB memory or higher
 * Hyper-V support (a Windows feature that must be enabled and may require some BIOS tweaking)

## Helpful Links

Here's a list of some good Android Emulators:  
[6 best Android emulators for PC](http://www.androidauthority.com/best-android-emulators-for-pc-655308/)

And a video about using Visual Studio Emulator for Android with Unity:  
[Testing Unity games on Android in Visual Studio](https://www.youtube.com/watch?v=T6sPpVwUQaU)

Here's the **official** breakdown of the percent of devices using certain Android versions, screen sizes/densities, and OpenGL versions:  
[Dashboards | Android Developer](https://developer.android.com/about/dashboards/index.html#Screens)

Here's the **official** breakdown of Android versions, codenames, and API levels:  
[Codenames, Tags, and Build Numbers](https://source.android.com/source/build-numbers.html)

And Unity's page on the Unity Remote app:  
[Unity Remote 4](http://docs.unity3d.com/Manual/UnityRemote4Android.html)