## <a name="how-onairvr-server-works">How onAirVR Server Works</a>
When an onAirVR server application is launched and the first scene is loaded, the first awaken AirVRCameraRig instantiates an [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) instance and starts it up. And each [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) registers itself to [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) in the scene (If no [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) exists in the scene, one instance of it is automatically instantiated). Then,
1. When the onAirVR App on a mobile VR device connects to the onAirVR server application,
2. [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) establishes a session and informs [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager).
3. [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) then finds an available [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig), and
4. Binds the [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) to the session.
5. Data from the client - such as the HMD orientation, input device values, etc. - are applied to the [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) through the session.
6. Meanwhile [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) renders video frames using child Unity cameras then encodes and sends the video frames back to the client.



![Figure 3.](/onairvr/onairvr-server-for-unity/wiki/images/fig3.png)



If you load a new scene containing [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s,
1. [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in the old scene are unbound from the current sessions, then
2. [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) tries to bind [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in the new scene to the sessions.



![Figure 4.](/onairvr/onairvr-server-for-unity/wiki/images/fig4.png)



<br><br>
## <a name="server-configuration">Server Configuration</a>
You can override network configuration and video encoding parameters by putting an [AirVRServerInitParams](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserverinitparams) on the scene where [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) will be started up. Then the [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver) replace the default configuration to one of the [AirVRServerInitParams](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserverinitparams). Please see [“API References”](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserverinitparams) for each field for detail.



![Figure 5.](/onairvr/onairvr-server-for-unity/wiki/images/fig5.png)



<br><br>
## <a name="multiple-players">Multiple Players</a>
onAirVR server acts like a video streaming server which streams realtime-rendered video frames to clients. So it’s possible that two or more clients are connecting and playing simultaneously. To make a scene with multiple players, you just need to :
1. Put two or more [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instances in the scene, and
2. Override the maximum client count to two or more using [AirVRServerInitParams](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserverinitparams).

Then when a session is established for a client, [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) finds one of available [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in the scene randomly then binds it to the session. 
Or if you implement [AirVRCameraRigManager.EventHandler](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-eventhandler), [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) requests you to select one of [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s through [AirVRCameraRigManager.EventHandler.AirVRCameraRigWillBeBound()](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-eventhandler-airvrcamerarigwillbebound).



![Figure 6.](/onairvr/onairvr-server-for-unity/wiki/images/fig6.png)



#### Note
There is a limitation on the number of encoding sessions depending on your graphics card. For example, NVIDIA Geforce graphics cards allow up to two encoding sessions due to licensing restrictions. In this case you must not make your content available for more than two clients simultaneously.



<br><br>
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



<br><br>
## <a name="camera-rig-tracking-models">Camera Rig Tracking Models</a>
[AirVRStereoCameraRig.TrackingModel](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-trackingmodel) defines how the eye cameras of a camera rig move along with the pose of HMD. You can choose one of tracking models for each [AirVRStereoCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig) :
1. Head
  * This tracking model follows the head model of mobile VR of your onAirVR client HMD, which commonly includes eye height (from neck), eye depth and interpupillary distance. You might want to read Oculus developer documentation for the head model of onAirVR App for Oculus Mobile.
2. InterpupillaryDistanceOnly
  * Two eye cameras rotate along with the pose of onAirVR client HMD, while keeping the interpupillary distance. You may consider this as Head model without eye height and eye depth.
3. NoPositionTracking
  * Eye cameras only rotate along with the pose onAirVR client HMD. You can adjust the position of each eye camera manually.

And there is one more model which is specifically designed for external motion tracking system integration like Valve’s Lighthouse, OptiTrack, etc. By attaching a tracker device onto your onAirVR client HMD you can achieve 6DOF mobile VR experience.

4. ExternalTracker
  * Eye cameras follow a tracker transform which is tracked by external motion tracking system.
  * Set the tracker transform which tracks the center position of eyes to [AirVRStereoCameraRig.externalTracker](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-externaltracker) and the tracking origin transform to [AirVRStereoCameraRig.externalTrackingOrigin](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrstereocamerarig-externaltrackingorigin). The below figure shows an example of how to integrate a Vive tracker with Valve’s Lighthouse using SteamVR plugin in Unity.



![Figure 9.](/onairvr/onairvr-server-for-unity/wiki/images/fig9.png)



<br><br>
## <a name="input">Input</a>
Using [AirVRInput](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput) class, you can get the values of input devices of a connected mobile HMD bound to an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig). As you can see in [“API References”](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput), you can use [AirVRInput](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput) class in the same manner with UnityEngine.Input except that [AirVRInput](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput) methods require an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) as an argument. Currently onAirVR mobile app supports GearVR Touchpad, Xbox Controller and GearVR Controller and the below figures describe input bindings of each input device. Also note that you can get the pose of a device tracked by sensor - HMD and GearVR Controller - using [AirVRInput.GetTrackedDevicePositionAndOrientation()](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrinput-gettrackeddevicepositionandorientation).

* GearVR Touchpad

![Figure 10.](/onairvr/onairvr-server-for-unity/wiki/images/fig10.png)



* XBox Controller

![Figure 11.](/onairvr/onairvr-server-for-unity/wiki/images/fig11.png)



* GearVR Controller

![Figure 12.](/onairvr/onairvr-server-for-unity/wiki/images/fig12.png)



<br><br>
## <a name="unity-event-system-integration-for-tracked-devices">Unity Event System Integration For Tracked Devices</a>
###### (experimental)
Like camera view point or mouse pointer in desktop UI environment, tracked devices - HMD or tracked controller -  are usually used as pointing devices in mobile VR UI. onAirVR Event System integrates such tracked devices into Unity Event System and you can use it in the same manner with Unity Event System. The below table describes which onAirVR Event System component corresponds to which Unity Event System component. Please see “B. Event System (experimental)” sample scene for an example of how to use onAirVR Event System in detail.

| Component | UnityEngine.EventSystems | onAirVR |
|-------------------|----------------------------------------|--------|
| Event system | EventSystem | AirVREventSystem |
| Input module | StandaloneInputModule, TouchInputModule, etc. | AirVRInputModule |
| Raycaster on Canvas | GraphicRaycaster | AirVRGraphicRaycaster<br>*(working on Canvas in world space only)* |
| Raycaster in physics | PhysicsRaycaster | AirVRPhysicsRaycaster |
| Pointer | UnityEngine.Camera, mouse pointer, etc. | AirVRGazePointer *(HMD)*<br> AirVRTrackedControllerPointer *(tracked controller)*<br> AirVRAutoSelectPointer *(tracks tracked controller if available; else does HMD)* |




![Figure 13.](/onairvr/onairvr-server-for-unity/wiki/images/fig13.png)



<br><br>
## <a name="audio">Audio</a>
[AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter) routes “stereo” audio rendered by Unity audio engine to connected clients. It must be attached to an GameObject on which a Unity’s AudioListener is attached. (Please see [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter) component in **CenterEyeAnchor** of **AirVRCameraRig** prefab.)

There are several options for input and output.
* Input
  * *AudioListener* : routes stereo audio heard by Unity’s AudioListener to clients
  * *AudioPlugin* : routes stereo audio passing through “AirVR Server Audio Output” audio plugin in a Unity’s AudioMixer to clients
* Output
  * *All* : broadcast audio to all of connected clients
  * *One* : routes audio to a specific client

In **AirVRCameraRig** prefab, [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter) routes AudioListener input to *All* output by default. Please see “C. Advanced” sample scene for an example which uses *AudioPlugin* as input.

For advanced audio application, you might want to see the code of [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter), in which it takes raw audio data from Unity audio engine then send them to clients using [AirVRServer.SendAudioFrame()](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver-sendaudioframe). You can use this method if you want to send your own raw audio directly, for example in the case you are using a 3rd-party or your own audio engine.

#### Note
“AirVR Server Audio Output” audio plugin uses “audio renderer ID” to send audio data to [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig). When you set *AudioPlugin* as input, you must (1) expose RendererID parameter of the plugin then (2) set it to [exposedRendererIDParameterName](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter-exposedrendereridparametername) field of [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter).



![Figure 13.5.](/onairvr/onairvr-server-for-unity/wiki/images/fig13h.png)

