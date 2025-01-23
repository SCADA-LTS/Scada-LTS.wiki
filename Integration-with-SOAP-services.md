### 1. In version 2.7.4.1 there will be a security corrected for SOAP services:
- Access to the endpoint from wsdl is available without logged:
/services/API?wsdl
- Access to service operations requires Basic Auth, via Https.
- A special soap-services user will be created with access only to SOAP services, you cannot login to the Application with it, user is disabled by default; (username: soap-services, default password: soap-services);

### 2. Integrate with SOAP services:

#### 2.1. You need to generate the keys:
[Configuration-of-HTTPS-communication-for-Tomcat](https://github.com/SCADA-LTS/Scada-LTS/wiki/Configuration-of-HTTPS-communication-for-Tomcat)

#### 2.2. The last step is to enable the soap-services user, for this you need to log in to the Admin, go to the "Users" tab, find "soap-services" and uncheck the "disabled" box and then click "save".

### 3. Use SOAP services:
Address:
https://localhost:8443/Scada-LTS/services/API?wsdl

The default password for soap-services user can be changed after logging in to the administrator, in the Users tab, find the soap-services user, enter the new password in the password field and click "save".

![soap](https://user-images.githubusercontent.com/35842300/205700399-20c363f2-1e26-40d8-a382-f5d1adf1026e.png)

***

## Example use of SOAP API

To edit values of your data points use writeStringData end point. For example:

![Image](https://github.com/user-attachments/assets/64b5dd73-7a3e-46f1-9889-d2192cd54b2f)

- vo:itemName = name of your data point
- vo:dataType = Java data type not Scada data type, DOUBLE will do in most cases
- vo:value = value you want your data point to be set at

For quality and timestamp you can use readData and check what are the parameters of point you want to modify:

![Image](https://github.com/user-attachments/assets/01903455-05d8-48b8-b895-122ec7df1f17)