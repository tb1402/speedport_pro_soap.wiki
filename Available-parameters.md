The following is a list of parameters, that can be used in order to retrieve data from the Speedport Pro via SOAP, for the request scheme, see [Indroduction](https://github.com/tb1402/speedport_pro_soap/wiki/indroduction).  

**Note: Each parameter must be enclosed in `<xsd:string>Parameter</xsd:string>`, in order for the XML-request to be valid.**

### Parameters (italic written ones need authentication):
* Device.DeviceInfo.UpTime (returns the uptime of the Speedport in seconds)
* _Device.DeviceInfo.X_T-ONLINE-DE_DeviceLog (returns an excerpt from the device log)_