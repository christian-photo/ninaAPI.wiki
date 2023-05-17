## Profile ("api/profile"):
POST parameters:
- Device: switch / change-value
- Action: switch -> the profile ID  
             change-value -> path to the property using '-' as seperator e.g. (CameraSettings-PixelSize)
- Parameter[0]: the value to be set

## Equipment ("api/equipment"):
POST parameters:
- Device: camera / telescope / focuser / rotator / filterwheel / dome / switch / guider / flatdevice / safetymonitor / sequence / application
- Action:
    - camera: connect / disconnect / abort-exposure
    - telescope: connect / disconnect / park / unpark
    - focuser: connect / disconnect / auto-focus
    - rotator: connect / disconnect
    - filterwheel: connect / disconnect
    - dome: connect / disconnect / open / close / stop
    - guider: connect / disconnect / start / stop
    - flatdevice: connect / disconnect
    - safteymonitor: connect / disconnect
    - sequence: start / stop / load / settarget
    - application: screenshot (png) / switch (switches the current application tab)
- Parameter[0]:
    - application: switch: equipment / skyatlas / framing / flatwizard / sequencer / imaging / options
    - sequence: load: [id associated with the sequence]
                settarget: [id associated with the target]


The class POST will get deserialized into: 
```cs
    public class POSTData
    {
        public string Device { get; set; }
        public string Action { get; set; }
        public List<object> Parameter { get; set; }
    }
```