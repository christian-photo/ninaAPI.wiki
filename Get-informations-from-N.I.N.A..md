## Profile ("api/profile"):
URL parameters: active, all
<details>

<summary>Examples</summary>

<table>
  <tr>
    <td>Sample calls</td>
    <td>Sample Response</td>
  </tr>
  <tr>
    <td>property=all</td>
    <td>

```json
{
  "Response": [
    {
      "Name": "ZWO ASI 120mm",
      "IsActive": false,
      "Id": "e80dfa8b-f7b1-4f23-8a0f-265feffeed91",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\e80dfa8b-f7b1-4f23-8a0f-265feffeed91.profile",
      "LastUsed": "2024-08-05T14:14:17.675386+02:00",
      "Description": "TPPA"
    },
    {
      "Name": "Canon 100-400mm",
      "IsActive": false,
      "Id": "3468d613-b966-4ad9-a443-23485bd64e2b",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\3468d613-b966-4ad9-a443-23485bd64e2b.profile",
      "LastUsed": "2024-08-05T14:14:07.2844246+02:00",
      "Description": ""
    },
    {
      "Name": "Samyang 135mm",
      "IsActive": false,
      "Id": "4c12df08-d16a-4156-a545-4bb6cde1c237",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\4c12df08-d16a-4156-a545-4bb6cde1c237.profile",
      "LastUsed": "2024-08-05T14:11:43.0232093+02:00",
      "Description": ""
    },
    {
      "Name": "Meade 752mm",
      "IsActive": false,
      "Id": "541c2a2a-08f7-44d0-80d1-12fe949b1e13",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\541c2a2a-08f7-44d0-80d1-12fe949b1e13.profile",
      "LastUsed": "2024-08-05T14:11:35.230297+02:00",
      "Description": ""
    },
    {
      "Name": "Canon 50mm",
      "IsActive": false,
      "Id": "680d2074-cadf-4354-8157-e021f7d031d1",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\680d2074-cadf-4354-8157-e021f7d031d1.profile",
      "LastUsed": "2024-08-05T14:09:12.5846136+02:00",
      "Description": ""
    },
    {
      "Name": "Test",
      "IsActive": false,
      "Id": "d91bdc56-b2cd-4b05-948f-e19de36f3674",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\d91bdc56-b2cd-4b05-948f-e19de36f3674.profile",
      "LastUsed": "2024-08-05T13:56:32.2099052+02:00",
      "Description": ""
    },
    {
      "Name": "Default-2024-08-06T12:00:27",
      "IsActive": true,
      "Id": "7f4afdbc-ce37-43b5-98a2-d6063829dce1",
      "Location": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\Profiles\\7f4afdbc-ce37-43b5-98a2-d6063829dce1.profile",
      "LastUsed": "0001-01-01T00:00:00",
      "Description": null
    }
  ],
  "Error": "",
  "Success": true,
  "Type": "API"
}
```
</td>
  <tr>
  <tr>
    <td>property=active</td>
    <td>

```json
{
  "Response": {
    "Id": "7f4afdbc-ce37-43b5-98a2-d6063829dce1",
    "LastUsed": "2024-08-06T12:00:28.8968579+02:00",
    "Name": "Default-2024-08-06T12:00:27",
    "Description": "",
    "ApplicationSettings": {
      "Culture": "en-GB",
      "LogLevel": 2,
      "DevicePollingInterval": 2,
      "SkyAtlasImageRepository": "",
      "SkySurveyCacheDirectory": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\FramingAssistantCache",
      "SelectedPluggableBehaviors": [],
      "PageSize": 50
    },
    "AstrometrySettings": {
      "Latitude": 0,
      "Longitude": 0,
      "Elevation": 0,
      "HorizonFilePath": ""
    },
    "CameraSettings": {
      "Id": "No_Device",
      "PixelSize": 3.8,
      "BayerPattern": 0,
      "BulbMode": 0,
      "SerialPort": "COM1",
      "BitDepth": 16,
      "RawConverter": 1,
      "MinFlatExposureTime": 0.2,
      "MaxFlatExposureTime": 20,
      "FileCameraFolder": "",
      "FileCameraExtension": null,
      "FileCameraUseBulbMode": false,
      "FileCameraIsBayered": false,
      "FLIEnableFloodFlush": false,
      "FLIFloodDuration": 1,
      "FLIFlushCount": 2,
      "FLIFloodBin": null,
      "FLIEnableSnapshotFloodFlush": false,
      "BitScaling": true,
      "CoolingDuration": 0,
      "WarmingDuration": 0,
      "Temperature": null,
      "BinningX": null,
      "BinningY": null,
      "Gain": null,
      "Offset": null,
      "USBLimit": null,
      "ReadoutMode": null,
      "ReadoutModeForSnapImages": null,
      "ReadoutModeForNormalImages": null,
      "QhyIncludeOverscan": false,
      "Timeout": 60,
      "DewHeaterOn": false,
      "ASCOMAllowUnevenPixelDimension": true,
      "MirrorLockupDelay": 0,
      "AtikGainPreset": 0,
      "AtikExposureSpeed": 0,
      "AtikWindowHeaterPowerLevel": 0,
      "BinAverageEnabled": false,
      "TrackingCameraASCOMServerEnabled": false,
      "TrackingCameraASCOMServerPipeName": "NINA.ASCOM.Camera.SBIG.Tracker",
      "FileCameraAlwaysListen": false,
      "FileCameraDownloadDelay": 0,
      "SBIGUseExternalCcdTracker": false,
      "TrackingCameraASCOMServerLoggingEnabled": false,
      "ZwoAsiMonoBinMode": false,
      "ASCOMCreate32BitData": false,
      "GenericCameraDewHeaterStrength": 10,
      "GenericCameraFanSpeed": 70,
      "BadPixelCorrection": true,
      "BadPixelCorrectionThreshold": 60,
      "TouptekAlikeUltraMode": true,
      "TouptekAlikeHighFullwell": false,
      "TouptekAlikeDewHeaterStrength": -1,
      "TouptekAlikeLEDLights": true
    },
    "ColorSchemaSettings": {
      "AltColorSchema": {
        "Name": "Dark",
        "PrimaryColor": "#FF550C18",
        "SecondaryColor": "#FF1B2A41",
        "BorderColor": "#FF550C18",
        "BackgroundColor": "#FF02010A",
        "SecondaryBackgroundColor": "#FF230409",
        "TertiaryBackgroundColor": "#FF2D060D",
        "ButtonBackgroundColor": "#FF550C18",
        "ButtonBackgroundSelectedColor": "#FF96031A",
        "ButtonForegroundColor": "#FF02010A",
        "ButtonForegroundDisabledColor": "#FF443730",
        "NotificationWarningColor": "#FF5E330B",
        "NotificationErrorColor": "#FF700000",
        "NotificationWarningTextColor": "#FF02010A",
        "NotificationErrorTextColor": "#FF02010A"
      },
      "ColorSchema": {
        "Name": "Persian Faint",
        "PrimaryColor": "#FFBDC3C7",
        "SecondaryColor": "#FF1D2731",
        "BorderColor": "#AA3F4141",
        "BackgroundColor": "#FF263238",
        "SecondaryBackgroundColor": "#FF2A2C31",
        "TertiaryBackgroundColor": "#FF2C3438",
        "ButtonBackgroundColor": "#FF007063",
        "ButtonBackgroundSelectedColor": "#FF00BCA6",
        "ButtonForegroundColor": "#FFFFFFFF",
        "ButtonForegroundDisabledColor": "#FF9E9E9E",
        "NotificationWarningColor": "#FF5E330B",
        "NotificationErrorColor": "#FF700000",
        "NotificationWarningTextColor": "#FFBDC3C7",
        "NotificationErrorTextColor": "#FFBDC3C7"
      }
    },
    "DomeSettings": {
      "Id": "No_Device",
      "ScopePositionEastWest_mm": 0,
      "ScopePositionNorthSouth_mm": 0,
      "ScopePositionUpDown_mm": 0,
      "DomeRadius_mm": 0,
      "GemAxis_mm": 0,
      "LateralAxis_mm": 0,
      "AzimuthTolerance_degrees": 2,
      "FindHomeBeforePark": false,
      "DomeSyncTimeoutSeconds": 120,
      "SynchronizeDuringMountSlew": false,
      "SyncSlewDomeWhenMountSlews": false,
      "RotateDegrees": 10,
      "CloseOnUnsafe": false,
      "ParkMountBeforeShutterMove": false,
      "RefuseUnsafeShutterMove": false,
      "RefuseUnsafeShutterOpenSansSafetyDevice": false,
      "ParkDomeBeforeShutterMove": false,
      "MountType": 0,
      "DecOffsetHorizontal_mm": 0,
      "SettleTimeSeconds": 1
    },
    "FilterWheelSettings": {
      "Id": "No_Device",
      "DisableGuidingOnFilterChange": false,
      "Unidirectional": false,
      "FilterWheelFilters": []
    },
    "FocuserSettings": {
      "Id": "No_Device",
      "UseFilterWheelOffsets": false,
      "AutoFocusStepSize": 50,
      "AutoFocusInitialOffsetSteps": 4,
      "AutoFocusExposureTime": 4,
      "AutoFocusMethod": 0,
      "ContrastDetectionMethod": 2,
      "AutoFocusDisableGuiding": false,
      "FocuserSettleTime": 0,
      "AutoFocusTotalNumberOfAttempts": 1,
      "AutoFocusNumberOfFramesPerPoint": 1,
      "AutoFocusInnerCropRatio": 1,
      "AutoFocusOuterCropRatio": 1,
      "BacklashIn": 0,
      "BacklashOut": 0,
      "AutoFocusBinning": 1,
      "AutoFocusUseBrightestStars": 0,
      "AutoFocusCurveFitting": 3,
      "BacklashCompensationModel": 1,
      "AutoFocusTimeoutSeconds": 600,
      "RSquaredThreshold": 0.7
    },
    "FramingAssistantSettings": {
      "LastSelectedImageSource": 4,
      "CameraHeight": 3500,
      "CameraWidth": 4500,
      "FieldOfView": 3,
      "Opacity": 0.2,
      "LastRotationAngle": 0,
      "SaveImageInOfflineCache": false
    },
    "GuiderSettings": {
      "DitherPixels": 5,
      "DitherRAOnly": false,
      "SettleTime": 10,
      "PHD2InstanceNumber": 1,
      "PHD2ServerUrl": "localhost",
      "PHD2ServerPort": 4400,
      "PHD2HistorySize": 100,
      "PHD2Path": "C:\\Program Files (x86)\\PHDGuiding2\\phd2.exe",
      "PHD2GuiderScale": 0,
      "SettlePixels": 1.5,
      "SettleTimeout": 40,
      "GuiderName": "PHD2",
      "AutoRetryStartGuiding": false,
      "AutoRetryStartGuidingTimeoutSeconds": 300,
      "MaxY": 4,
      "MetaGuideUseIpAddressAny": false,
      "MetaGuidePort": 1277,
      "MGENFocalLength": 1000,
      "MGENPixelMargin": 10,
      "MetaGuideMinIntensity": 100,
      "MetaGuideDitherSettleSeconds": 30,
      "MetaGuideLockWhenGuiding": false,
      "PHD2ROIPct": 100,
      "PHD2ProfileId": null,
      "SkyGuardServerUrl": "localhost",
      "SkyGuardServerPort": 18700,
      "SkyGuardPath": "",
      "SkyGuardCallbackPort": 8000,
      "SkyGuardTimeLapsChecked": false,
      "SkyGuardValueMaxGuiding": 1,
      "SkyGuardTimeLapsGuiding": 60,
      "SkyGuardTimeLapsDitherChecked": false,
      "SkyGuardValueMaxDithering": 1,
      "SkyGuardTimeLapsDithering": 60,
      "SkyGuardTimeOutGuiding": 5,
      "GuideChartRightAscensionColor": "#FF0000FF",
      "GuideChartDeclinationColor": "#FFFF0000",
      "GuideChartShowCorrections": true
    },
    "ImageFileSettings": {
      "FilePath": "C:\\Users\\<Username>\\Documents\\N.I.N.A",
      "FilePattern": "$$DATEMINUS12$$\\$$IMAGETYPE$$\\$$DATETIME$$_$$FILTER$$_$$SENSORTEMP$$_$$EXPOSURETIME$$s_$$FRAMENR$$",
      "FilePatternDARK": "",
      "FilePatternFLAT": "",
      "FilePatternBIAS": "",
      "FileType": 1,
      "TIFFCompressionType": 0,
      "XISFCompressionType": 0,
      "XISFChecksumType": 2,
      "XISFByteShuffling": false,
      "FITSCompressionType": 0,
      "FITSAddFzExtension": true,
      "FITSUseLegacyWriter": true
    },
    "ImageSettings": {
      "AutoStretchFactor": 0.2,
      "BlackClipping": -2.8,
      "AnnotateImage": false,
      "DebayerImage": true,
      "DebayeredHFR": true,
      "UnlinkedStretch": true,
      "AnnotateUnlimitedStars": false,
      "StarSensitivity": 1,
      "NoiseReduction": 0,
      "SharpCapSensorAnalysisFolder": null,
      "DetectStars": true,
      "AutoStretch": true
    },
    "MeridianFlipSettings": {
      "Recenter": true,
      "MinutesAfterMeridian": 5,
      "MaxMinutesAfterMeridian": 10,
      "UseSideOfPier": true,
      "SettleTime": 30,
      "PauseTimeBeforeMeridian": 0,
      "AutoFocusAfterFlip": false,
      "RotateImageAfterFlip": false
    },
    "PlateSolveSettings": {
      "PlateSolverType": 5,
      "BlindSolverType": 3,
      "AstrometryURL": "http://nova.astrometry.net",
      "AstrometryAPIKey": "",
      "CygwinLocation": "",
      "SearchRadius": 30,
      "PS2Location": "",
      "PS3Location": "",
      "Regions": 5000,
      "ExposureTime": 2,
      "Threshold": 1,
      "RotationTolerance": 1,
      "NumberOfAttempts": 10,
      "ReattemptDelay": 2,
      "Filter": null,
      "AspsLocation": "C:\\Program Files\\astap\\astap.exe",
      "ASTAPLocation": "C:\\Program Files\\astap\\astap.exe",
      "DownSampleFactor": 0,
      "MaxObjects": 500,
      "Sync": false,
      "SlewToTarget": false,
      "Binning": 1,
      "Gain": -1,
      "BlindFailoverEnabled": true,
      "TheSkyXHost": "localhost",
      "TheSkyXPort": 3040,
      "PinPointCatalogType": 3,
      "PinPointCatalogRoot": "C:\\GSC11\\",
      "PinPointMaxMagnitude": 20,
      "PinPointExpansion": 40,
      "PinPointAllSkyApiKey": "",
      "PinPointAllSkyApiHost": "nova.astrometry.net"
    },
    "RotatorSettings": {
      "Id": "No_Device",
      "Reverse": true,
      "Reverse2": false,
      "RangeType": 0,
      "RangeStartMechanicalPosition": 0
    },
    "FlatDeviceSettings": {
      "Id": "No_Device",
      "Name": null,
      "PortName": null,
      "SettleTime": 0,
      "FilterSettings": {},
      "TrainedFlatExposureSettings": []
    },
    "SequenceSettings": {
      "TemplatePath": "",
      "ParkMountAtSequenceEnd": false,
      "CloseDomeShutterAtSequenceEnd": true,
      "ParkDomeAtSequenceEnd": true,
      "WarmCamAtSequenceEnd": false,
      "TimeSpanInTicks": 0,
      "DefaultSequenceFolder": "C:\\Users\\<Username>\\Documents\\N.I.N.A",
      "SequenceCompleteCommand": null,
      "SequencerTemplatesFolder": "C:\\Users\\<Username>\\Documents\\N.I.N.A\\Templates",
      "SequencerTargetsFolder": "C:\\Users\\<Username>\\Documents\\N.I.N.A\\Targets",
      "StartupSequenceTemplate": "",
      "CoolCameraAtSequenceStart": false,
      "UnparMountAtSequenceStart": true,
      "OpenDomeShutterAtSequenceStart": false,
      "CollapseSequencerTemplatesByDefault": false,
      "DoMeridianFlip": false,
      "DisableSimpleSequencer": false
    },
    "SwitchSettings": {
      "Id": "No_Device"
    },
    "TelescopeSettings": {
      "Id": "No_Device",
      "Name": "",
      "MountName": "",
      "FocalLength": "NaN",
      "FocalRatio": "NaN",
      "SnapPortStart": ":SNAP1,1#",
      "SnapPortStop": "SNAP1,0#",
      "SettleTime": 5,
      "NoSync": false,
      "PrimaryReversed": false,
      "SecondaryReversed": false,
      "TelescopeLocationSyncDirection": 0,
      "TimeSync": true
    },
    "WeatherDataSettings": {
      "Id": "No_Device",
      "OpenWeatherMapAPIKey": "",
      "TheWeatherCompanyAPIKey": "",
      "WeatherUndergroundAPIKey": "",
      "WeatherUndergroundStation": ""
    },
    "FlatWizardSettings": {
      "FlatCount": 10,
      "HistogramMeanTarget": 0.5,
      "HistogramTolerance": 0.1,
      "DarkFlatCount": 0,
      "OpenForDarkFlats": false,
      "AltitudeSite": 0,
      "FlatWizardMode": 0
    },
    "PlanetariumSettings": {
      "StellariumHost": "localhost",
      "StellariumPort": 8090,
      "CdCHost": "localhost",
      "CdCPort": 3292,
      "TSXHost": "localhost",
      "TSXPort": 3040,
      "TSXUseSelectedObject": false,
      "HNSKYHost": "localhost",
      "HNSKYPort": 7700,
      "C2AHost": "localhost",
      "C2APort": 5876,
      "SkytechXHost": "localhost",
      "SkytechXPort": 2055,
      "PreferredPlanetarium": 0
    },
    "SnapShotControlSettings": {
      "Gain": -1,
      "Filter": null,
      "ExposureDuration": 1,
      "Save": false,
      "Loop": false
    },
    "SafetyMonitorSettings": {
      "Id": "No_Device"
    },
    "PluginSettings": {
      "pluginStorage": {
        "0f1d10b6-d306-4168-b751-d454cbac9670": {
          "IntermediateSavePath": "C:\\Users\\<Username>\\AppData\\Local\\NINA\\HocusFocusIntermediate",
          "NoiseReductionRadius": 4
        }
      }
    },
    "GnssSettings": {
      "GnssSource": 0
    },
    "DockPanelSettings": {
      "ShowImagingHistogram": true,
      "CameraInfoOnly": false,
      "FilterWheelInfoOnly": false,
      "FocuserInfoOnly": false,
      "RotatorInfoOnly": false,
      "SwitchInfoOnly": false,
      "FlatDeviceInfoOnly": false
    },
    "AlpacaSettings": {
      "NumberOfPolls": 1,
      "PollInterval": 100,
      "DiscoveryPort": 32227,
      "DiscoveryDuration": 2,
      "ResolveDnsName": false,
      "UseIPv4": true,
      "UseIPv6": false,
      "UseHttps": false
    },
    "ImageHistorySettings": {
      "ImageHistoryLeftSelected": 1,
      "ImageHistoryRightSelected": 2
    }
  },
  "Error": "",
  "Success": true,
  "Type": "API"
}
```
</td>
</tr>
</table>
</details>


## Imagehistory ("api/history"):
URL parameters:
- property: count / list (gets information about an image at the specified index)
- parameter: any integer (the index of the ImageHistoryPoint, -1 for all)
<details>

<summary>Examples</summary>

<table>
  <tr>
    <td>Sample calls</td>
    <td>Sample Response</td>
  </tr>
  <tr>
    <td>property=count</td>
    <td>

```json
{
  "Response": {
    "Count": 1
  },
  "Error": "",
  "Success": true,
  "Type": "API"
}
```
</td>
  <tr>
  <tr>
    <td>property=list (with specified index via parameter)</td>
    <td>

```json
{
  "Response": [
    {
      "RmsText": "Tot: 0.00 (0.00\")",
      "RotatorPosition": 0,
      "Mean": 4999.872975260417,
      "MAD": 67,
      "IsBayered": false,
      "Rms": 0,
      "Id": 1,
      "Temperature": 0,
      "TargetName": "",
      "Filter": "",
      "FocuserPosition": 0,
      "Median": 5000,
      "RotatorMechanicalPosition": 0,
      "Type": "LIGHT",
      "StDev": 99.96175243887936,
      "LocalPath": "C:\\Users\\Christian\\Documents\\N.I.N.A\\2024-08-06\\LIGHT\\2024-08-06_12-07-52___0.00s_0000.fits",
      "DateTime": "2024-08-06T12:07:52.9345727+02:00",
      "HFR": 0,
      "Filename": "2024-08-06_12-07-52___0.00s_0000.fits",
      "Stars": 0,
      "Duration": 0,
      "AutoFocusPoint": "null",
      "Index": 1
    }
  ],
  "Error": "",
  "Success": true,
  "Type": "API"
}
```
or using parameter=-1
```json
{
  "Response": [
    {
      "RmsText": "Tot: 0.00 (0.00\")",
      "RotatorPosition": 0,
      "Mean": 4999.872975260417,
      "MAD": 67,
      "IsBayered": false,
      "Rms": 0,
      "Id": 1,
      "Temperature": 0,
      "TargetName": "",
      "Filter": "",
      "FocuserPosition": 0,
      "Median": 5000,
      "RotatorMechanicalPosition": 0,
      "Type": "LIGHT",
      "StDev": 99.96175243887936,
      "LocalPath": "C:\\Users\\Christian\\Documents\\N.I.N.A\\2024-08-06\\LIGHT\\2024-08-06_12-07-52___0.00s_0000.fits",
      "DateTime": "2024-08-06T12:07:52.9345727+02:00",
      "HFR": 0,
      "Filename": "2024-08-06_12-07-52___0.00s_0000.fits",
      "Stars": 0,
      "Duration": 0,
      "AutoFocusPoint": "null",
      "Index": 1
    },
    {
      "RmsText": "Tot: 0.00 (0.00\")",
      "RotatorPosition": 0,
      "Mean": 4999.4578125,
      "MAD": 68,
      "IsBayered": false,
      "Rms": 0,
      "Id": 2,
      "Temperature": 0,
      "TargetName": "",
      "Filter": "",
      "FocuserPosition": 0,
      "Median": 5000,
      "RotatorMechanicalPosition": 0,
      "Type": "LIGHT",
      "StDev": 100.05050494238027,
      "LocalPath": "C:\\Users\\Christian\\Documents\\N.I.N.A\\2024-08-06\\LIGHT\\2024-08-06_12-13-03___0.00s_0001.fits",
      "DateTime": "2024-08-06T12:13:03.2573822+02:00",
      "HFR": 0,
      "Filename": "2024-08-06_12-13-03___0.00s_0001.fits",
      "Stars": 0,
      "Duration": 0,
      "AutoFocusPoint": "null",
      "Index": 2
    }
  ],
  "Error": "",
  "Success": true,
  "Type": "API"
}
```
</td>
</tr>
</table>
</details>

## Sequence ("api/sequence"):
URL parameters:
- property: list (returns the currently running sequence)

## Equipment ("api/equipment"):
URL parameters:
- property: camera / telescope / focuser / filterwheel / guider / dome / rotator / safteymonitor / flatdevice / switch / image / weather
- parameter: the quality of the image (0-100), -1 for fullsize png
- index: index of the image in history to return, -1 for latest