**AirVRCameraRig** prefab has been removed in version 2.0, so you must remove the prefabs from your scenes. In addition, an *AirVRStereoCameraRig* component automatically create components for audio or event system responsiveness, so you have to remove all related components included in the previous **AirVRCameraRig** prefab.

1. "Unpack Prefab Completely" for all **AirVRCameraRig**s in your scenes.
2. Remove *AirVRServerAudioOutputRouter* and *AudioListener* component from **CenterEyeAnchor**.

![Figure 19.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig19.png)

3. Remove *AirVRPointer* from **LeftHandAnchor** and **RightHandAnchor** if exists.

![Figure 20.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig20.png)
