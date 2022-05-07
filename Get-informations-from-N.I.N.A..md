**Note: All of the listed below, have the ability to return all available properties when replacing the specified property with "all"  
Every device inherits from [DeviceInfo](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/DeviceInfo.cs?at=release%2F2.0) you can also get information from  

| Resource | Link |
|----------|------|
| Camera   | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyCamera/CameraInfo.cs?at=release%2F2.0) |
| Telescope | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyTelescope/TelescopeInfo.cs?at=release%2F2.0) |
| Focuser | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyFocuser/FocuserInfo.cs?at=release%2F2.0) |
| Filterwheel | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyFilterWheel/FilterWheelInfo.cs?at=release%2F2.0) |
| Guider | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyGuider/GuiderInfo.cs?at=release%2F2.0) |
| Dome | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyDome/DomeInfo.cs?at=release%2F2.0) |
| Rotator | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyRotator/RotatorInfo.cs?at=release%2F2.0) |
| Safetymonitor | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MySafetyMonitor/SafetyMonitorInfo.cs?at=release%2F2.0) |
| Flatdevice | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MyFlatDevice/FlatDeviceInfo.cs?at=release%2F2.0) |
| Switch | [Link](https://bitbucket.org/Isbeorn/nina/src/9e9dc6d0e15b9198d02ee018d8f05e2b0169dbae/NINA.Equipment/Equipment/MySwitch/SwitchInfo.cs?at=release%2F2.0) | 
| profile | Either "all" (short information about every profile) or "active" for detailed information about the active profile |
| history | Either "all" (information about every picture in the Image history) or an integer to get information about the image at this index. "count" to get the count of images in the history |
| sequence | Either "all" (returns all targets) or an integer to get informations about the target at this index. "count" to get the count of targets in the sequence. "image" to get the latest captured image (base64 encoded jpg)

---

## Profile ("api/get/profile"):
URL parameters: 
- property: active / all

## Imagehistory ("api/get/history"):
URL parameters:
- property: count / list
- parameter: any integer (the index of the ImageHistoryPoint, -1 for all)

## Sequence ("api/get/sequence"):
URL parameters:
- property: list

## Equipment ("api/get/equipment"):
URL parameters:
- property: camera / telescope / focuser / filterwheel / guider / dome / rotator / safteymonitor / flatdevice / switch