All equipment can: "connect" and "disconnect"

| Resource | Action |
|----------|--------|
| Sequence | "start", "stop" (only works if the sequence was started using the "start" action |
| Application | "switch-{tab}" (equipment, skyatlas, framing, flatwizard, sequencer, imaging, options), "screenshot" (captures a screenshot of the current window and sends it base64 encoded as a png) |
| Camera | "abortexposure" stops the running exposure |
| Telescope | "park" and "unpark" |
| Guider |"start" and "stop", starts or stops guiding |

## Profile ("api/profile"):
POST parameters:
- property: switch / change-value
- parameter: switch -> the profile ID  
             change-value -> path to the property using '-' as seperator e.g. (CameraSettings-PixelSize)
- value: the value to be set

## Equipment ("api/equipment"):
POST parameters:
- property: camera / telescope / focuser / rotator / filterwheel / dome / switch / guider / flatdevice / safetymonitor / sequence / application
- parameter:
    - camera: connect / disconnect / abort-exposure
    - telescope: connect / disconnect / park / unpark
    - focuser: connect / disconnect / auto-focus
    - rotator: connect / disconnect
    - filterwheel: connect / disconnect
    - dome: connect / disconnect / open / close / stop
    - guider: connect / disconnect / start / stop
    - flatdevice: connect / disconnect
    - safteymonitor: connect / disconnect
    - sequence: start / stop
    - application: screenshot (png) / switch (switches the current application tab)
- value:
    - application: switch: equipment / skyatlas / framing / flatwizard / sequencer / imaging / options


The class POST will get deserialized into: 
```cs
    public class POSTData
    {
        public string Device { get; set; }
        public string Action { get; set; }
        public List<object> Parameter { get; set; }
    }
```