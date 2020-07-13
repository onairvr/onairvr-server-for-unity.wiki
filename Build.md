onAirVR Server for Unity supports only 64bit architecture. So you must set ‘Architecture’ in Build Settings to ‘x86_64’ before you build.

![Figure 14.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig14.png)



And you have to distribute the built application with dependent libraries as below :
* **cudart64_102.dll**
  * *C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v10.2\bin\cudart64_102.dll*

Finally, an onAirVR server license file must be in the directory the executable is in. You can use *onairvr.license* - which is in *Assets/onAirVR/Server/Editor/Misc/* - included in our package.

![Figure 15.](https://github.com/onairvr/onairvr-server-for-unity/wiki/images/fig15.png)
