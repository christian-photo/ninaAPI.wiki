All equipment can: "connect" and "disconnect"

| Resource | Action |
|----------|--------|
| Sequence | "start", "stop" (only works if the sequence was started using the "start" action |
| Application | "switch-{tab}" (equipment, skyatlas, framing, flatwizard, sequencer, imaging, options), "screenshot" (captures a screenshot of the current window and sends it base64 encoded as a jpg) |
| Camera | "abortexposure" stops the running exposure |
| Telescope | "park" and "unpark" |
| Guider |"start" and "stop", starts or stops guiding |

## Profile ("api/set/profile"):
URL parameters:
- property: switch / change-value
- parameter: switch -> the profile ID  
             change-value -> path to the property using '-' as seperator e.g. (CameraSettings-PixelSize)
- value: the value to be set
