The Speedport Pro provides, alongside the web interface, a SOAP interface, which is exposed at port 49443.
As the "443" in number might suggest, this port uses https communication, although no certificate is used.

## Base request scheme
A request follows basic SOAP header and data scheme and is structured as follows:

* URL: https://<ip_address_of_speedport>:49443/
* Method: POST
* Needed headers:
  * Accept: \*/\*
  * SOAPAction: urn:telekom-de:device:TO_InternetGatewayDevice:2#GetParameterValues (IMPORTANT!)
  * Content-Type: text/xml; charset=utf-8
* Body: 
```xml
<soap-env:Envelope xmlns:soap-env="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
                   xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:telekom-de.totr64-2-n">
    <soap-env:Body>
         <cwmp:GetParameterValues xmlns:cwmp="urn:dslforum-org:cwmp-1-0">
            <cwmp:ParameterNames length="--number_of_entries_--">
                <entry__to__fetch>entry.description</entry__to__fetch>
            </cwmp:ParameterNames>
        </cwmp:GetParameterValues>
    </soap-env:Body>
</soap-env:Envelope>`
```

In the above base scheme `<entry__to__fetch>entry.description</entry__to__fetch>` represents a field, in which you specify the data, you would like to fetch from the Speedport, for more information on which possibilities are available, see [available parameters](https://github.com/tb1402/speedport_pro_soap/wiki/available-parameters).   
The placeholder `--number_of_entries_--` simply specifies the number of entries in the request.

## Authenticated request
If you want to request data like the device log, an ipv6 address for a interface or other sensitive data, you will need authentication.  
The algorithm used for authentication is a basic SOAP digest auth, as specified in [RFC 2069](http://tools.ietf.org/html/rfc2069), if you are unfamiliar with it read [Basic SOAP Authentication](https://github.com/tb1402/speedport_pro_soap/wiki/Basic-SOAP-Authentication).  

In order to get the nonce from the Speedport Pro, you have to send your request, which contains sensitive fields, once. In the response you will find the authentication header(`WWW-Authenticate`) containing the nonce as well as the realm.  
The username for the auth is "dslf-config" and the password is yours from the web configuration menu.

After you calculated the response, just add the Authorization header to your request from before and resend it, now you can access the data.  
`Authorization: Digest username="dslf-config", realm="<given_realm>", nonce="<given_nonce>", uri="/", response="<calculated_response>", algorithm=MD5`