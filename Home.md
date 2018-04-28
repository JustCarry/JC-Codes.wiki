Welcome to the JC-Codes wiki!

- How can i install the package ?

By writing ``npm i jc-codes`` command!

- How can i use the package ?

require the package then write ``<packagename>.use(<codenumber>,<options>);``

Ex. 
```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();
jc.use(1, {client: client, message: 'Pong!'}); // Using ping pong code

client.login('token');
```



**Note: this package is only using for "Discord.js"**

