The Speedport Pro provides, alongside the web interface, a SOAP interface, which is exposed at port 49443.
As the "443" in number might suggest, this port uses https communication, although no certificate is used.

## Base request scheme
A request follows basic SOAP header and data scheme and is structured as follows:

* URL: https://<ip_address_of_speedport>:49443/
* Method: POST
* Needed headers:
  * Accept: */*
  * SOAPAction: urn:telekom-de:device:TO_InternetGatewayDevice:2#GetParameterValues (IMPORTANT!)
  * Content-Type: text/xml; charset=utf-8
* Body: ~~~~```xml
     <soap-env:Envelope xmlns:soap-env="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"   xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:telekom-de.totr64-2-n">
       <soap-env:Body>
         <cwmp:GetParameterValues xmlns:cwmp="urn:dslforum-org:cwmp-1-0">
           <cwmp:ParameterNames length="--number_of_entries_--">
              <entry__to__fetch>entry.description</entry__to__fetch>
           </cwmp:ParameterNames>
         </cwmp:GetParameterValues>
       </soap-env:Body>
     </soap-env:Envelope>`
```~~~~  

In the above base scheme `<entry__to__fetch>entry.description</entry__to__fetch>` represents a field, in which you specify the data, you would like to fetch from the Speedport, for more information on which possibilities are available, see [available parameters](https://github.com/tb1402/speedport_pro_soap/wiki/available-parameters).   
The placeholder `--number_of_entries_--` simply specifies the number of entries in the request.

## Authenticated request
