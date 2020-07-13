## <a name="how-onairvr-server-works">How onAirVR Server Works</a>
When an onAirVR server application is launched and the first scene is loaded, the first awaken AirVRCameraRig instantiates an [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) instance and starts it up. And each [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) registers itself to [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) in the scene (If no [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) exists in the scene, one instance of it is automatically instantiated). Then,
1. When the onAirVR App on a mobile VR device connects to the onAirVR server application,
2. [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) establishes a session and informs [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager).
3. [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) then finds an available [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig), and
4. Binds the [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) to the session.
5. Data from the client - such as the HMD orientation, input device values, etc. - are applied to the [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) through the session.
6. Meanwhile [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) renders video frames using child Unity cameras then encodes and sends the video frames back to the client.



![Figure 3.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig3.png)



If you load a new scene containing [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s,
1. [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in the old scene are unbound from the current sessions, then
2. [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) tries to bind [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in the new scene to the sessions.



![Figure 4.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig4.png)



<br>

## <a name="server-settings">Server Settings</a>
You can set the server settings including network configuration and rendering framerate in Project Settings.



![Figure 5.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig5.png)

```
License File : string
```
* The path of an onAirVR server license file which the built executable will use. 
(In editor, *Assets/onAirVR/Server/Editor/Misc/onairvr.license* is used always. See [“Build”](/onairvr/onairvr-server-for-unity/wiki/Build) for detail.)

```
Max Client Count : int
```
* The maximum number of clients which can be connected simultaneously

```
Port : int
```
* onAirVR server port number

```
Adaptive Frame Rate : bool
```
* Enable [Adaptive Framerate](/onairvr/onairvr-server-for-unity/wiki/Programming-Guide#adaptive-framerate)

```
Minimum Frame Rate : int
```
* The minimum rendering framerate when no client is connected


<br>

## <a name="adaptive-framerate">Adaptive Framerate</a>
(Though only Oculus Quest is officially supported) each client may have its own appropriate video framerate, so onAirVR server needs to vary its rendering framerate for the current client. If *Adaptive Framerate* in Project Settings is enabled, onAirVR server turns VSync off and dynamically adjusts the application framerate to the video framerate requested by the client.

<br>

## <a name="multiple-players">Multiple Players</a>
onAirVR server acts like a video streaming server which streams realtime-rendered video frames to clients. So it’s possible that two or more clients are connecting and playing simultaneously. To make a scene with multiple players, you just need to :
1. Put two or more [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instances in the scene, and
2. Ensure that the maximum client count in [Project Settings](/onairvr/onairvr-server-for-unity/wiki/Programming-Guide#server-settings) is two or more.

Then when a session is established for a client, [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) finds one of available [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in the scene randomly then binds it to the session. 
Or if you implement [AirVRCameraRigManager.EventHandler](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-eventhandler), [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) requests you to select one of [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s through [AirVRCameraRigManager.EventHandler.AirVRCameraRigWillBeBound()](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-eventhandler-airvrcamerarigwillbebound).



![Figure 6.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig6.png)



#### Note
There is a limitation on the number of encoding sessions depending on your graphics card. For example, NVIDIA Geforce graphics cards allow up to two encoding sessions due to licensing restrictions. In this case you must not make your content available for more than two clients simultaneously.



<br>

## <a name="event-handling">Event Handling</a>
There are two main components where events you might be interested in are occurred - [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) and [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager). If you would like to do something for the events you need to
1. Implement [AirVRServer.EventHandler](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver-eventhandler) interface and set to [AirVRServer.Delegate](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver-delegate), and/or
2. Implement [AirVRCameraRigManager.EventHandler](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-eventhandler) interface and set to [AirVRCameraRigManager.managerOnCurrentScene.Delegate](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-manageroncurrentscene).

Please see [“API References”](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver-eventhandler) for detail.

```c#
void Awake() {
    AirVRServer.Delegate = this;
}

public void AirVRServerFailed(string reason) {
    Debug.Log(reason);
}

public void AirVRServerClientConnected(int clientHandle) {}

public void AirVRServerClientDisconnected(int clientHandle) {}
```
```c#
void Awake() {
    AirVRCameraRigManager.managerOnCurrentScene = this;
}

public void AirVRCameraRigWillBeBound(int clientHandle, AirVRClientConfig config, List<AirVRCameraRig> availables, out AirVRCameraRig selected) {
    selected = availables.Count > 0 ? selected[0] : null;
}

public void AirVRCameraRigActivated(AirVRCameraRig cameraRig) {}

public void AirVRCameraRigDeactivated(AirVRCameraRig cameraRig) {}

public void AirVRCameraRigHasBeenUnbound(AirVRCameraRig cameraRig) {}
```


<br>

## <a name="input">Input</a>
Using [AirVRInput](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput) class, you can get the values of Oculus Touch controllers bound to an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig). As you can see in [“API References”](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput), you can use [AirVRInput](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput) class in the same manner with UnityEngine.Input except that [AirVRInput](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput) methods require an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) as an argument. 

Please read "Raw Mapping" in [Oculus Quest documentation - Map Controllers](https://developer.oculus.com/documentation/unity/unity-ovrinput/) to see how each axis or button is mapped to Oculus Touch.


<br>

## <a name="unity-event-system-integration-for-tracked-devices">Unity Event System Integration</a>
Like camera view point or mouse pointer in desktop UI environment, the hand controllers are used as pointing devices in mobile VR UI. onAirVR Event System integrates them into Unity Event System and you can use it in the same manner with Unity Event System. The below table describes which onAirVR Event System component corresponds to which Unity Event System component. 

| Component | UnityEngine.EventSystems | onAirVR |
|-------------------|----------------------------------------|--------|
| Event system | EventSystem | AirVREventSystem |
| Input module | StandaloneInputModule, TouchInputModule, etc. | AirVRInputModule |
| Raycaster on Canvas | GraphicRaycaster | AirVRGraphicRaycaster<br>*(working on Canvas in world space only)* |
| Raycaster in physics | PhysicsRaycaster | [AirVRStereoCameraRig.Raycast Physics](https://github.com/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-raycast-physics)<br>*(left/right hand anchor raycasts physics)* |
| Pointer | UnityEngine.Camera, mouse pointer, etc. | [AirVRStereoCameraRig.Event System Responsive](https://github.com/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-event-system-responsive)<br>*(left/right hand controller interacts to the event system)*|

Please see “B. Event System” sample scene for an example of how to use onAirVR Event System in detail.

![Figure 13.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig13.png)



<br>

## <a name="audio">Audio</a>
[AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter) routes “stereo” audio rendered by Unity audio engine to connected clients. It must be attached to an *GameObject* on which a *UnityEngine.AudioListener* is attached.

Note that [AirVRStereoCameraRig.Send Audio](https://github.com/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-send-audio) automatically creates [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter) at **CenterEyeAnchor**. However, in advanced use cases, you may want to disable [AirVRStereoCameraRig.Send Audio](https://github.com/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-send-audio) and manually add the router component to any other transform.

There are several options for input and output.
* Input
  * *AudioListener* : routes stereo audio heard by Unity’s AudioListener to clients
  * *AudioPlugin* : routes stereo audio passing through “AirVR Server Audio Output” audio plugin in a Unity’s AudioMixer to clients
* Output
  * *All* : broadcast audio to all of connected clients
  * *One* : routes audio to a specific client

For advanced audio application, you might want to see the code of [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter), in which it takes raw audio data from Unity audio engine then send them to clients using [AirVRServer.SendAudioFrame()](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver-sendaudioframe). You can use this method if you want to send your own raw audio directly, for example in the case you are using a 3rd-party or your own audio engine.

#### Note
“AirVR Server Audio Output” audio plugin uses “audio renderer ID” to send audio data to [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig). When you set *AudioPlugin* as input, you must (1) expose RendererID parameter of the plugin then (2) set it to [exposedRendererIDParameterName](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter-exposedrendereridparametername) field of [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter).



![Figure 13.5.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig13h.png)

<br>

## <a name="camera-rig-tracking-models">Camera Rig Tracking Models</a>
This feature is going to be deprecated. Please use the default model *Head* only.
