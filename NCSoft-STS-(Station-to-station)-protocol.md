Introduction
------------

Aion NA Communication server is _64.25.44.10:6600_

Packets are mainly xml-ish content encoded in ASCII with a POST STS header which include information like the length of the content, request identification, ... 

Don't forget to add control character like carriage return, line feed, etc (\r,\n,\r\n) when writing your packets.

POST /Sts/Ping STS/1.0
----------------------
This doesnt have any feedback from the server.<br/>
I guess this is use to keep the connection alive / avoiding timeouts like a SMTP noop command would.<br/>

Example of sending this packet: <br/>
```js
socket.write("POST /Sts/Ping STS/1.0\r\nl:0\r\n\r\n","ascii");
```

POST /Sts/Connect STS/1.0
-------------------------

Is use to init the connection and should be followed by `POST /Auth/LoginStart STS/1.0`

Example of a /Sts/Connect :

```xml
POST /Sts/Connect STS/1.0
l:224
<Connect>
<ConnType>400</ConnType>
<Address>192.168.0.2</Address>
<ProductType>0</ProductType>
<AppIndex>1</AppIndex>
<Epoch>565032826</Epoch>
<Program>1400</Program>
<Build>1001</Build>
<Process>3096</Process>
</Connect>
```

- `POST /Sts/Connect STS/1.0` Header command<br/>
- `l:i` i (int) representing the xml content length so the server knows where the whole packet content ends.<br/>

- `<Address>some lan ip</Address>`
  This is your local ip and the value is set to the first nic found (This might not be the addresse from the real nic that you use to go online).
  You can use the package [ip](https://www.npmjs.com/package/ip) for node to get the same result (use ip.local)
  
- `<Epoch>time in seconde</Epoch>`
  Store it because you will need it in other packets.
  For node i recommend using the package [moment](https://www.npmjs.com/package/moment) to make the calculation, it is more simple.
  Here is an example of how to get the correct value for this field: 
```js
const moment = require('moment');
var epoch = (moment.utc().unix() - moment.utc('2001-01-01 00:00:00', 'YYYY-MM-DD HH:mm:ss').unix());
```
- `<Process>pid number</Process>`

  the pid number of our app.
  Just use node process for this :
  ```js
  const process = require('process');
  let pid = process.pid.toString();
  ```
- Remaining fields seems to be specific for Aion ?

Example of sending this packet :
```js
var content = `<Connect>\n<ConnType>400</ConnType>\n<Address>${ip.local}</Address>\n<ProductType>0</ProductType>\n<AppIndex>1</AppIndex>\n<Epoch>${epoch}</Epoch>\n<Program>1400</Program>\n<Build>1001</Build>\n<Process>${pid}</Process>\n</Connect>\n`
socket.write(`POST /Sts/Connect STS/1.0\r\nl:${content.length}\r\n\r\n${content}`,"ascii");
```

POST /Auth/LoginStart STS/1.0
------------------------------
  
  This packet and following will have additional header information
  
```xml
POST /Auth/LoginStart STS/1.0
s:1 
p:*192.168.0.2 0 1 0 565032826
l:106
<Request>
<LoginName>your email account</LoginName>
<NetAddress>your public ip</NetAddress>
</Request>
```

- `POST /Auth/LoginStart STS/1.0` header command
- `s:1` step identification, each new request will have this value incremented; reponse will add a R to tell which step it answers to (s:1R in this case) 
- `p:*192.168.0.2 0 1 0 565032826` this is your local ip and epoch from above in connect; I have no idea what the `0 1 0` are for tho.
- `l:106` length of the xml content
- xml field are self explanatory.
  
And you will get your first success reply from the server (yeah)
```xml  
STS/1.0 200 OK
l:229
s:1R
<Reply>
<KeyData>a scary string</KeyData>
</Reply>
```

- `l:229` xml response length
- `s:1R` reponse to step 1
- `<KeyData>string</KeyData>` server challenge


POST /Auth/KeyData STS/1.0
--------------------------

You need to respond to with another scary string by computing a sha(256?) string made with your credentials (account**:**password) and the KeyData received earlier (`POST /Auth/LoginStart STS/1.0`).<br/>
A failed attempt (wrong password etc) will give you this :<br/>
```xml
STS/1.0 400 ErrBadPasswd
s:2R
l:71

<Error code="11" datacenter="3" server="1128" module="4" line="4016"/>
```