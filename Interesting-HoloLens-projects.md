# HoloLens open source projects and demos

Shows a collection of open source projects and demos that I've come across.

## Microsoft's contributions

- [Holographic Academy tutorials](https://developer.microsoft.com/nl-nl/windows/holographic/academy): Great learning resource
- [Holographic Academy source code](https://github.com/Microsoft/HolographicAcademy)
- [HoloToolkit](https://github.com/Microsoft/HoloToolkit)
- [HoloToolkit-Unity](https://github.com/Microsoft/HoloToolkit-Unity)
- [WindowsDevicePortalWrapper](https://github.com/Microsoft/WindowsDevicePortalWrapper)
- [GalaxyExplorer](https://github.com/Microsoft/GalaxyExplorer)
- [HoloJS](https://github.com/Microsoft/HoloJS): **Provides a framework for creating holographic apps using JavaScript and WebGL**

## HoloLens CompanionKit
[Link](https://github.com/Microsoft/HoloLensCompanionKit)

This is a toolkit style repo for code bits and components that do not run on HoloLens but pair with HoloLens to build experiences. HoloLensCompanionKit contains the following feature areas:

### [Holographic Remoting Host](https://github.com/Microsoft/HoloLensCompanionKit/blob/master/RemotingHostSample/README.md)
This code sample shows how to create a desktop or UWP app that provides holographic content via remoting. Holographic remoting allows your app to host holographic content on a desktop PC, or on a UWP device such as the XBox One, allowing access to more system resources and making it possible to integrate holographic views into existing desktop PC software. This code sample includes desktop, UWP, and UWP XAML projects that all provide remoting content.

To enable it while working with Unity, see [here](https://developer.microsoft.com/en-us/windows/holographic/unity_play_mode) or follow this [guide](https://blogs.unity3d.com/2016/09/29/introducing-holographic-emulation).

### [HoloLens Commander](https://github.com/Microsoft/HoloLensCompanionKit/blob/master/HoloLensCommander/README.md)
HoloLens Commander is a Universal Windows application that demonstrates using the Windows Device Portal in a classroom environment. It enables observation and management of one or more HoloLens devices. This application is built upon the open source Windows Device Portal Wrapper project and is used by the Microsoft HoloLens team in the Holographic Academy.

### [Kinect IPD](https://github.com/Microsoft/HoloLensCompanionKit/blob/master/KinectIPD/README.md)
Using the Kinect to set your intrapupil distance.

### [Mixed Remote View Compositor](https://github.com/Microsoft/HoloLensCompanionKit/blob/master/MixedRemoteViewCompositor/README.md)
Mixed Remote View Compositor(MRVC) provides the ability for developers to incorporate near real-time viewing of HoloLens experiences from within a viewing application. This is achieved through low level Media Foundation components that use a lightweight network layer to transmit the data from the device to a remote pc viewing application. Through the Media Foundation capture pipeline, the sink components capture and encode the live camera data with its associated data. The data is then transmitted to the remote viewing application that will be decoded and displayed with respect to the device transformations. There are two methods of operation:

  1. Low latency mixed reality capture (MRC)
     - Provides the ability to create a MRC companion app experience with lower latency (~150ms)
     - Similar to Device Portal and Companion app experiences for mixed reality capture
  2. Mixed Remote View Compositing
     - Provides the ability to composite the mixed reality capture on a remote machine, allowing the HoloLens user experience to remain at full frame rate
     - Capture HoloLens camera images (PV camera) with its transformation data and transmits data to a remote application.
     - Using an additional network connection, synchronize scene and input state data to reflect any changes to the world objects.
     - Composite a rendered frame of the scene object with PV camera image to re-create a mixed reality image.

## Skype + Hololens for remote support. 
- [Here](https://www.youtube.com/watch?v=rQg8ntWhe6Q) is an example were it is used to decorate a new location.
- [Fraunhofer FIT](https://www.youtube.com/watch?v=1QFMPo5k6p0) uses it to connect a cable.
- [Japanese Airlines demo with a big engine](https://www.youtube.com/watch?v=RciYcA8X9EQ)
- [VR + Hololens for remote support](https://www.youtube.com/watch?v=vs--gu9q91s)

## Smart home
- Turn on/off your lights, tv, sonos, see the sensor status and much more in my TNO colleague Arnoud de Jong's home [here](https://www.youtube.com/watch?v=PdoZ_nE33ag).

## Bentley has also developed a couple of nice applications
- [Overview on youtube](https://www.youtube.com/results?search_query=bentley+hololens)
- [BIM model in 3D context](https://www.youtube.com/watch?v=ey1B0ExtviE)
- [Plant maintenance I](https://www.youtube.com/watch?v=QTuKcm8s4QQ)
- [Plant maintenance II](https://www.youtube.com/watch?v=lYptlaO9rKw). With logbook, avatar, warning indicator, graphs, placing virtual pipe]
- [Subsurface investigation](https://www.youtube.com/watch?v=X5toh03lL7A&list=PLtGlRvNjq90-aGESA1OsYeVL09v0OjeJ0)
- [AVEVA - 3D oil platform](https://www.youtube.com/watch?v=pLMTKN_Wn3c)

## GIS based application (for urban planning, oil & gas):
- [London City Skyline](https://www.youtube.com/watch?v=KilkHpM_-b0).
- [ESRI City engine](https://www.youtube.com/watch?v=LJmSig_MNc4).
- [Geospatial-Intelligence-Viewer](https://forums.hololens.com/discussion/2564/prostar-geospatial-intelligence-viewer), which also has a [film on youtube](https://www.youtube.com/watch?v=L-x_lZn3w4I).
- [Holo Terrain from Windows Store](https://www.youtube.com/watch?time_continue=2&v=8L8DwfeUypQ)
- [Using ESRI 3D data](https://www.youtube.com/watch?v=hE9GXpZTwAs)
- [Architecture example](https://blogs.microsoft.com/transform/feature/design-revolution-microsoft-hololens-mixed-reality-changing-architects-world/?ocid=newsletter_ema_omc_hol_architects) and [video](https://www.youtube.com/watch?time_continue=4&v=1gmkJqW0WFQ)

## Medical examples
- [MediSIM demo - HoloLens abdominal simulator](https://www.youtube.com/watch?v=JGiVVObY0Ew)
- [Hololens build 2016 conference - installed by default on Hololens](https://www.youtube.com/watch?v=GBs471Ki8HE). [Other version](https://www.youtube.com/watch?v=h4M6BTYRlKQ).

## Trading floor 
- [Example](https://www.youtube.com/watch?v=0NogltmewmQ)

## TouchLine GooRoo Assembly support
[Link](https://www.youtube.com/watch?v=8f_Jt251oYQ) Fix the power cable of a device.

## CSI like Room Modeller 
[Link](https://github.com/ywj7931/Hololens_Image_Based_Texture)
Kind of CSI demo, where many pictures are taken from the room, and added to the 3D depth model of the room. 
[Youtube](https://www.youtube.com/watch?v=UGIU6A14Zf4)

# Pokemon Demo
[Github](https://github.com/KennyWdev/PokeLens-Demo), [Movie](http://www.digitaltrends.com/virtual-reality/pokmon-microsoft-hololens-poklens-github-demo-files)

## Fire door and extinguisher inspector
[Youtube](https://www.youtube.com/watch?v=f_BqzPxxfro)

## Buy your kitchen using Hololens (from Lowes)
[Youtube](https://www.youtube.com/watch?v=lCRH50qyVd4#t=322.286448)

## FitBox IPD
[Link - page includes a link to a binary](https://github.com/jbienzms/HoloTools/tree/master/FitBoxIPD)
The FitBox and IPD tool was developed for those who frequently give demonstrations of HoloLens at meetup groups or other events. It serves two purposes:

1. Replicates the opening screen of the Calibration app, which helps users make sure they've positioned the device correctly.
2. Allows the IPD to be set quickly using a voice command instead of needing a companion PC and the Device Portal.
The FitBox IPD tool should only be used in demonstration scenarios that require the device to be reconfigured quickly. In these scenarios, a high quality opticians pupilometer (like this) should be used to measure the IPD.
Outside of this unique scenario, users should continue to leverage the built-in Calibration app to adjust the device for their eyes.

## Subtitles
[Link](https://github.com/Lumaere/SubtitlesIRL)
Uses Text2Speech to show subtitles in the Hololens (aid for hearing impaired people)

## Facial recognition for the Microsoft Hololens.  
[Link](https://github.com/UoA-eResearch/hololens_facial_recognition)
Air tap or click with the clicker to take a photo/post it to the Face API
 
## HoloLens + BIM: 
[Link](https://github.com/rondagdag/hololens-littlebits)
Building information modeling (BIM) design and construction validation tool in Hololens. The idea is to overlay a BIM model over Real World in Hololens and have IoT and BIM content integration. https://www.youtube.com/watch?v=1SLxA_5NHI8 

# Alternatives
## ODG 4K AR preview (no gesture control – small mousepad on the glasses)
[Youtube](https://www.youtube.com/watch?v=xVhF3ai44Xo)
[Youtube](https://www.youtube.com/watch?v=gOhd3vPN3EM)

## Meta2 
[Youtube](https://www.youtube.com/watch?v=jHHa1BNCDcA#t=1017.121152)
	

