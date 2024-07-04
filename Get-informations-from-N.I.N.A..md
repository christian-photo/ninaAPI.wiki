## Profile ("api/profile"):
URL parameters: 
- property: active / all

## Imagehistory ("api/history"):
URL parameters:
- property: count / list (gets information about an image at the specified index)
- parameter: any integer (the index of the ImageHistoryPoint, -1 for all)

## Sequence ("api/sequence"):
URL parameters:
- property: list (returns the currently running sequence)

## Equipment ("api/equipment"):
URL parameters:
- property: camera / telescope / focuser / filterwheel / guider / dome / rotator / safteymonitor / flatdevice / switch / image / weather
- parameter: the quality of the image (0-100), -1 for fullsize png
- index: index of the image in history to return, -1 for latest