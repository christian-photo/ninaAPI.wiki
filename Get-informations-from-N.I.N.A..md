## Profile ("api/profile"):
URL parameters: 
- property: active / all

## Imagehistory ("api/history"):
URL parameters:
- property: count / list
- parameter: any integer (the index of the ImageHistoryPoint, -1 for all)

## Sequence ("api/sequence"):
URL parameters:
- property: current / id (returns all available sequences with their ids)

## Equipment ("api/equipment"):
URL parameters:
- property: camera / telescope / focuser / filterwheel / guider / dome / rotator / safteymonitor / flatdevice / switch / image (returns the latest captured image)
- parameter: image -> the quality of the jpg (0-100), -1 for fullsize png