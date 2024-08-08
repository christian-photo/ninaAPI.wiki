Welcome to the ninaAPI wiki!
This is a plugin for an advanced API for the imaging software [Nighttime imaging 'n' astronomy](https://nighttime-imaging.eu/)
[Here](https://github.com/rennmaus-coder/ninaAPI/wiki/Get-information-from-N.I.N.A.) you can see, how you can get information from N.I.N.A.  
[Here](https://github.com/rennmaus-coder/ninaAPI/wiki/Control-N.I.N.A.) you can see, how you can do things with N.I.N.A.  

with API key: You have to send the API key over the request header (apikey = <your_key>)

if no compression is specified, all images are sent as png (base64 encoded). Else they are sent as jpg (base64 encoded)

All response bodies have one of the following formats: 
```json
{
  "Response": {},
  "Error": "",
  "Success": true,
  "Type": "API"
}
```
or if the Response is a collection
```json
{
  "Response": [],
  "Error": "",
  "Success": true,
  "Type": "API"
}
```

The Type is either "API" or "SOCKET"