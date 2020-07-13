### <a name="airvrserver">AirVRServer</a>
Fundamental component responsible for onAirVR server startup/shutdown, video encoder and network configuration and client connection management. It also includes methods to send audio.



##### Static Properties
<a name="airvrserver-delegate"></a>
```c#
AirVRServer.EventHandler Delegate
```
* Instance of interface through which events are notified




##### Static Functions
<a name="airvrserver-sendaudioframe"></a>
```c#
void SendAudioFrame(AirVRCameraRig cameraRig, float[] data, int sampleCount, int channels, double timestamp);
void SendAudioFrameToAllCameraRigs(float[] data, int sampleCount, int channels, double timestamp)
```
* Sends raw audio data directly to the client of a camera rig.
* Parameters
  * *cameraRig* : camera rig to which you want to send audio data
  * *data* : raw audio data in which each sample is represented in float
  * *sampleCount* : the number of samples in data
  * *channels* : the number of channels. the first two channels are considered as left and right channels.
  * *timestamp* : the timestamp of audio data (in seconds).

----


### <a name="airvrserver-eventhandler">AirVRServer.EventHandler</a>
Interface through which [AirVRServer](#airvrserver) events are notified. You might implement this interface and set to [AirVRServer.Delegate](#airvrserver-delegate) to do something for events on server errors or client connections. The below figure describes what events are occurred when in [AirVRServer](#airvrserver).




![Figure 17.](/onairvr/onairvr-server-for-unity/wiki/images/fig17.png)



##### Public Functions
<a name="airvrserver-eventhandler-airvrserverfailed"></a>
```c#
void AirVRServerFailed(string reason)
```
* Called when onAirVR server fails to startup
* Parameters
  * *reason* : reason why startup is failed

<a name="airvrserver-eventhandler-airvrserverclientconnected"></a>
```c#
void AirVRServerClientConnected(int clientHandle)
```
* Called when a client is connected.
* Parameters
  * *clientHandle* : the connection handle of the connected client

<a name="airvrserver-eventhandler-airvrserverclientdisconnected"></a>
```c#
void AirVRServerClientDisconnected(int clientHandle)
```
* Called when a connected client is disconnected.
* Parameters
  * *clientHandle* : the connection handle of the client

---



### <a name="airvrcamerarigmanager">AirVRCameraRigManager</a>
Is responsible for binding [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)s in a scene to the sessions of connections to onAirVR clients. It is guaranteed that there is an [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) instance in a scene as long as the scene contains more than one [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig).



##### Static Properties
<a name="airvrcamerarigmanager-delegate"></a>
```c#
AirVRCameraRigManager.EventHandler Delegate
```
* Instance of interface through which events are notified

<a name="airvrcamerarigmanager-manageroncurrentscene"></a>
```c#
AirVRCameraRigManager managerOnCurrentScene
```
* The instance on the current scene

---



### <a name="airvrcamerarigmanager-eventhandler">AirVRCameraRigManager.EventHandler</a>
Interface through which [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager) events are notified. You might implement this interface and set to [AirVRCameraRigManager.Delegate](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager-delegate) to do something for events occurred for [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig). The below figure describes what events are occurred in [AirVRCameraRigManager](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarigmanager).




![Figure 18.](/onairvr/onairvr-server-for-unity/wiki/images/fig18.png)


##### Public Functions
<a name="airvrcamerarigmanager-eventhandler-airvrcamerarigwillbebound"></a>
```c#
void AirVRCameraRigWillBeBound(int clientHandle, AirVRClientConfig config, List<AirVRCameraRig> availables, out AirVRCameraRig selected)
```
* Called just before an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) is bound to a session of [AirVRServer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserver). You must choose an instance of [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) and assign it to parameter selected, which might be one in parameter availables or one you’ve just instantiated in this method.
* Parameters
  * *clientHandle* : the connection handle of the connected client
  * *config* : configuration for the connected client
  * *availables* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instances in your scene which are not bound to any session yet
  * *selected* : the [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance you’ve selected to bind. Assign null if you want to reject this binding.

<a name="airvrcamerarigmanager-eventhandler-airvrcamerarigactivated"></a>
```c#
void AirVRCameraRigActivated(AirVRCameraRig cameraRig)
```
* Called when a user puts on the HMD.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to the client of the user

<a name="airvrcamerarigmanager-eventhandler-airvrcamerarigdeactivated"></a>
```c#
void AirVRCameraRigDeactivated(AirVRCameraRig cameraRig)
```
* Called when a user takes off the HMD.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to the client of the user

<a name="airvrcamerarigmanager-eventhandler-airvrcamerarighasbeenunbound"></a>
```c#
void AirVRCameraRigHasBeenUnbound(AirVRCameraRig cameraRig)
```
* Called just after an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) has been unbound from a session.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance which was bound to the session

---



### <a name="airvrclientconfig">AirVRClientConfig</a>
Configuration values requested from a connected client, such as the arrangement of eyes, field of view (FOV), frame rate of video, etc.



##### Properties
<a name="airvrclientconfig-type"></a>
```c#
AirVRClientType type
```
* The type of the client. *Always “Stereoscopic” currently.*

<a name="airvrclientconfig-videowidth"></a>
```c#
int videoWidth
```
* The width of video to send to the client

<a name="airvrclientconfig-videoheight"></a>
```c#
int videoHeight
```
* The height of video to send to the client

<a name="airvrclientconfig-framerate"></a>
```c#
float framerate
```
* Frame rate of encoded video to send to the client

<a name="airvrclientconfig-fov"></a>
```c#
float fov
```
* Vertical field of view of cameras, in degree

<a name="airvrclientconfig-ipd"></a>
```c#
float ipd
```
* Distance between the left and right eyes, in meter

<a name="airvrclientconfig-userid"></a>
```c#
string userID
```
* User ID which is specified in onAirVR App. Read [“Best Practices”](/onairvr/onairvr-server-for-unity/wiki/Best-Practices) for detail.

---



### <a name="airvrcamerarig">AirVRCameraRig</a>
Abstract base class for manipulating cameras which render video frames to send to onAirVR clients.




##### Properties
<a name="airvrcamerarig-type"></a>
```c#
AirVRClientType type
```
* The type of [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) (read only). *Always “Stereoscopic” currently.*

<a name="airvrcamerarig-isboundtoclient"></a>
```C#
bool isBoundToClient
```
* True if this is bound to a client through a session currently (read only).


<a name="airvrcamerarig-isactive"></a>
```C#
bool isActive
```
* True if the bound client is activated (read only).


##### Public Functions
<a name="airvrcamerarig-getconfig"></a>
```c#
AirVRClientConfig GetConfig()
```
* Returns the configuration values requested from the client this camera rig is bound to.

<a name="airvrcamerarig-recenterpose"></a>
```c#
void RecenterPose()
```
* Recenters the pose of the client.

<a name="airvrcamerarig-disconnect"></a>
```c#
void Disconnect()
```
* Disconnects from the connected client this camera rig is bound to.

---



### <a name="airvrstereocamerarig">AirVRStereoCameraRig</a> 
###### inherits from [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig)
A set of cameras which render stereoscopic video frames to send to a client of “Stereoscopic” type.

##### Fields On Inspector
```
Tracking Model : enum
```
* Use *Head* only. (It is going to be deprecated.)

<a name="airvrstereocamerarig-event-system-responsive"></a>
```
Event System Responsive : enum
```
* Selects which hand controller responds to *AirVREventSytem*.
    * None
    * Left : left controller only
    * Right : right controller only
    * Both : both controllers

<a name="airvrstereocamerarig-render-controllers-on-client"></a>
````
Render Controllers On Client : bool
````
* The client overlays the visual representation of the controllers. (See [Controller Overlay](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/Programming-Guide#controller-overlay) of [onAirVR Client for Oculus Mobile](https://github.com/onairvr/onairvr-client-for-oculus-mobile))

<a name="airvrstereocamerarig-raycast-graphic"></a>
```
Raycast Graphic : bool
```
* The event system responsive controllers raycast graphic via AirVRGraphicRaycaster.

<a name="airvrstereocamerarig-raycast-physics"></a>
```
Raycast Physics : bool
```
* The event system responsive controllers raycast physics.

<a name="airvrstereocamerarig-physics-raycast-event-mask"></a>
```
Physics Raycast Event Mask : LayerMask
```
* Specifies the event mask to raycast physics

<a name="airvrstereocamerarig-send-audio"></a>
```
Send Audio : bool
```
* If true, adds a [AirVRServerAudioOutputRouter](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter) to **CenterEyeAnchor** then send audio using it.

<a name="airvrstereocamerarig-audio-input"></a>
```
Audio Input : enum
```
* See [AirVRServerAudioOutputRouter.Input](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter-input)

<a name="airvrstereocamerarig-target-audio-mixer"></a>
```
Target Audio Mixer : UnityEngine.Audio.AudioMixer
```
* See [AirVRServerAudioOutputRouter.targetAudioMixer](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter-targetaudiomixer)

<a name="airvrstereocamerarig-exposed-renderer-id-parameter-name"></a>
```
Exposed Renderer ID Parameter Name : string
```
* See [AirVRServerAudioOutputRouter.exposedRendererIDParameterName](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrserveraudiooutputrouter-exposedrendereridparametername)


##### Properties
<a name="airvrstereocamerarig-lefteyecamera"></a>
```c#
Camera leftEyeCamera
```
* Camera which acts as the left eye. This renders the left side of a video frame for stereoscopic video type.

<a name="airvrstereocamerarig-righteyecamera"></a>
```c#
Camera rightEyeCamera
```
* Camera which acts as the right eye. This renders the right side of a video frame for stereoscopic video type.

<a name="airvrstereocamerarig-lefteyeanchor"></a>
```c#
Transform leftEyeAnchor
```
* Transform of leftEyeCamera

<a name="airvrstereocamerarig-centereyeanchor"></a>
```c#
Transform centerEyeAnchor
```
* Transform of the center of two eye cameras

<a name="airvrstereocamerarig-righteyeanchor"></a>
```c#
Transform rightEyeAnchor
```
* Transform of rightEyeCamera

<a name="airvrstereocamerarig-lefthandanchor"></a>
```c#
Transform leftHandAnchor
```
* Transform of leftHandAnchor

<a name="airvrstereocamerarig-righthandanchor"></a>
```c#
Transform rightHandAnchor
```
* Transform of rightHandAnchor

---



### <a name="airvrinput">AirVRInput</a>
Provides methods to get Oculus Touch values of the client an [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) are bound to. Please read "Raw Mapping" in [Oculus Quest documentation - Map Controllers](https://developer.oculus.com/documentation/unity/unity-ovrinput/) to see how each axis or button is mapped to Oculus Touch.


##### Static Functions
<a name="airvrinput-isdeviceavailable"></a>
```c#
bool IsDeviceAvailable(AirVRCameraRig cameraRig, AirVRInput.Device device)
```
* Returns true if an input device is available on the client which *cameraRig* is bound to.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to a client
  * *device* : the type of the input device
* **AirVRInput.Device**
  * *HeadTracker* : tracks the head pose
  * *LeftHandTracker* : tracks the left controller
  * *RightHandTracker* : tracks the right controller
  * *Controller* : represents all input values of both controllers

<a name="airvrinput-get"></a>
```c#
Vector2 Get(AirVRCameraRig cameraRig, AirVRInput.Axis2D axis);
float Get(AirVRCameraRig cameraRig, AirVRInput.Axis axis);
bool Get(AirVRCameraRig cameraRig, AirVRInput.Button button)
```
* Returns the value of an axis or a button of the controllers of the client which *cameraRig* is bound to.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to a client
  * *axis/button* : one of axes/buttons of the controllers

<a name="airvrinput-getdown"></a>
```c#
bool GetDown(AirVRCameraRig cameraRig, AirVRInput.Button button)
```
* Returns true if a button of the controllers of the client which *cameraRig* is bound to is pressed during the frame.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to a client
  * *button* : one of buttons of the controllers

<a name="airvrinput-getup"></a>
```c#
bool GetUp(AirVRCameraRig cameraRig, AirVRInput.Button button)
```
* Returns true if a button of the controllers of the client which *cameraRig* is bound to is released during frame.
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to a client
  * *button* : one of buttons of the controllers

<a name="airvrinput-setvibration"></a>
```c#
void SetVibration(AirVRCameraRig cameraRig, Device device, float frequency, float amplitude);
void SetVibration(AirVRCameraRig cameraRig, Device device, AnimationCurve frequency, AnimationCurve amplitude)
```
* Requests a vibration to the device
* Parameters
  * *cameraRig* : [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to a client
  * *device* : the type of the input device. (*LeftHandTracker* or *RightHandTracker* is available.)
  * *frequency* : the vibration frequency
  * *amplitude* : the vibration amplitude

---



### <a name="airvrserveraudiooutputrouter">AirVRServerAudioOutputRouter</a>
Routes “stereo” audio rendered by Unity audio engine to connected clients. Must be attached to a GameObject on which Unity’s AudioListener is attached. Please read [“Programming Guide - Audio”](/onairvr/onairvr-server-for-unity/wiki/Programming-Guide#audio) section how it works.



##### Variables
<a name="airvrserveraudiooutputrouter-input"></a>
```c#
Input input
```
* Audio source to send to connected clients
* **Input**
  * *AudioListener*
    * takes stereo audio heard by Unity’s AudioListener as input
  * ​*AudioPlugin*
    * takes stereo audio passing through “AirVR Server Audio Output” audio plugin as input

<a name="airvrserveraudiooutputrouter-output"></a>
```c#
Output output
```
* Destination to which onAirVR server will send audio
* **Output**
  * *All*
    * broadcast audio to all connected clients
  * *One*
    * send audio only to a specific client

<a name="airvrserveraudiooutputrouter-targetaudiomixer"></a>
```c#
UnityEngine.Audio.AudioMixer targetAudioMixer
```
* Unity’s AudioMixer containing “AirVR Server Audio Output” audio plugin. *Used only when input is “AudioPlugin”.*

<a name="airvrserveraudiooutputrouter-exposedrendereridparametername"></a>
```c#
string exposedRendererIDParameterName
```
* Exposed parameter name of RendererID parameter of “AirVR Server Audio Output” audio plugin in targetAudioMixer. *Used only when input is “AudioPlugin”.*

<a name="airvrserveraudiooutputrouter-targetcamerarig"></a>
```c#
AirVRCameraRig targetCameraRig
```
* [AirVRCameraRig](/onairvr/onairvr-server-for-unity/wiki/API-References#airvrcamerarig) instance bound to a client to which want to send audio. *Used only when output is “One”.*

