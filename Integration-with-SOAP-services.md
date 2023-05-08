### 1. In version 2.7.4.1 there will be a security corrected for SOAP services:
- Access to the endpoint from wsdl is available without logged:
/services/API?wsdl
- Access to service operations requires Basic Auth, via Https.
- A special soap-services user will be created with access only to SOAP services, you cannot login to the Application with it, user is disabled by default; (username: soap-services, default password: soap-services);

### 2. Integrate with SOAP services:

#### 2.1. You need to generate the keys:
1. Login to the user system on which you want to launch tomcat with the application, and execute the command there: (if keytool not installed go to JAVA_HOME/bin, keytool included with the JRE)

`keytool -keystore scada-lts.jks -storepass changeit -deststoretype jks -genkeypair -keyalg RSA -alias tomcat -dname "CN=localhost, OU=Scada-LTS, O=Scada-LTS, L=Krakow , ST=Malopolskie, C=PL" -ext "SAN=DNS:localhost,IP:127.0.0.1"`

This command will create a file in home directory logged user:
`scada-lts.jks`

2. Next, you need to update the tomcat configuration with https communication, for this purpose, in file:
`CATALINA_HOME/conf/server.xml `
 you need to add an additional connector in <Service> tag:
```
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
clientAuth="false" sslProtocol="TLS"
keystoreFile="${user.home}/scada-lts.jks" keystorePass="changeit"
compression="on"/>
```

3. Run Tomcat with Scada-LTS, after stared Tomcat execute in command line:

`keytool -printcert -sslserver 127.0.0.1:8443 -rfc >> public.crt`

This command will create a file in home directory logged user:
`public.crt`

4. Last step import public.crt to JVM cacerts (default password to cacerts is 'changeit'):

`keytool -importcert -alias tomcat -keystore $JAVA_HOME/lib/security/cacerts -storepass changeit -file public.crt`

If you get an error:

`keytool error: java.lang.Exception: Input not an X.509 certificate`

it means the crt file is corrupted, you need to repeat step 3.

#### 2.2. The third step is to enable the soap-services user, for this you need to log in to the Admin, go to the "Users" tab, find "soap-services" and uncheck the "disabled" box and then click "save".

### 3. Use SOAP services:
Address:
https://localhost:8443/Scada-LTS/services/API?wsdl

The default password for soap-services user can be changed after logging in to the administrator, in the Users tab, find the soap-services user, enter the new password in the password field and click "save".

![soap](https://user-images.githubusercontent.com/35842300/205700399-20c363f2-1e26-40d8-a382-f5d1adf1026e.png)