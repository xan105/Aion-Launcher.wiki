The Gameforge official Aion launcher gets some information from a remote server with the following ip:<br/> `update.aion.gfsrv.net (79.110.83.91)` on port `27500`.

The tcp packets contains only a simple string "Aion-LIVE" or "Gameforge" with some binary data.

Because of these binary data, it is easier to send a copy of the packet's content in hexadecimal format.

Here are the hex that I have found :

- Aion.bin current argument list : `0f0002000a0941494f4e2d4c495645`
- Available sliders (News in the middle of the launcher) : `110005000a0941494f4e2d4c49564510`
- Get the update torrent tracker url : `0f0003000a0941494f4e2d4c495645` 
- List of available languages for the game : `0f0008000a0941494f4e2d4c495645`
- List of litestep : `0f0009000a0941494f4e2d4c495645`

Here is an example of how to get the current Aion args from the gameforge server in node.js using net.socket :

```js
const net = require('net');

function getArgs() {

   const HOST = 'update.aion.gfsrv.net';
   const PORT = 27500;
   const timeout = 600;
   const hex = "0f0002000a0941494f4e2d4c495645";

   return new Promise((resolve, reject) => {
   
   let client = new net.Socket();
   
      client.setTimeout(timeout, () => { 
        reject(`Timeout of ${timeout}ms reached.`); 
        client.destroy();  
      });
   
      client.connect(PORT, HOST, () => { client.write(hex,"hex") });
      
      client.once('connect', () => client.setTimeout(0));
      
      client.on('data', function(data){
        console.log("receiving data from gameforge");
        
        let response = data.toString().match(/-[a-z0-9\:.]+/g); //regex to match only -arg:value
        resolve(response);
        client.end();
        
      });

      client.on('error', function(err) {
         reject(err);
         client.end();
      });

   });
}

getArgs()
.then( (result) => { console.log(result) })
.catch( (err) => { console.error(err) });
```