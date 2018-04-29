**Welcome to the JC-Codes wiki!**



- How can i install the package ?


By writing ``npm i jc-codes`` command!

- How can i use the package ?


require the package then write ``<packagename>.setClient(<client>);``


then write the code you wanna exec ``<packagename>.add(<codenumber>[,<options>])``


then exec it! ``<packagename>.exec()``


### Example: 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client
jc.add('onMessage', { message: 'ping', reply: '[user], Pong!' }); // Using onMessage code, example for ping pong,
jc.add('onJoin', { message: 'Welcome there, [user] have joined to our server', channel: 'channel-id', role: jc.getRole('New member', 'guild-id') } )
jc.getRole('New member', 'guild-id'); // Returns the id of 'New member' role
jc.exec( ); // Exec codes

client.login('token');
```



**Note: this package is only using for "Discord.js"**

