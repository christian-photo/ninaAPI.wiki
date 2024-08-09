Welcome to the ninaAPI wiki!
This is a plugin for an advanced API for the imaging software [Nighttime imaging 'n' astronomy](https://nighttime-imaging.eu/)

## V1:
- [Here](https://github.com/rennmaus-coder/ninaAPI/wiki/Get-information-from-N.I.N.A.) you can see, how you can get information from N.I.N.A.  
- [Here](https://github.com/rennmaus-coder/ninaAPI/wiki/Control-N.I.N.A.) you can see, how you can do things with N.I.N.A.

## V2
V2 is a restructred version of V1, with some new features. It is recommended to be used instead of V1. The documentation for V2 can be found [here](https://github.com/rennmaus-coder/ninaAPI/wiki/V2)

---
If your api is using a key, you have to send it in the request header (apikey = <your_key>)

if no compression is specified, all images are sent as png (base64 encoded), else they are sent as jpg (base64 encoded)

All response bodies have one of the following formats: 
```json
{
  "Response": {},
  "Error": "",
  "StatusCode": 200,
  "Success": true,
  "Type": "API"
}
```
or if the Response is a collection
```json
{
  "Response": [],
  "Error": "",
  "StatusCode": 200,
  "Success": true,
  "Type": "API"
}
```

The Type is either "API" or "SOCKET"