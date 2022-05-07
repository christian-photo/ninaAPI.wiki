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
- property: camera / telescope / focuser / filterwheel / guider / dome / rotator / safteymonitor / flatdevice / switch / image (returns the latest captured image)