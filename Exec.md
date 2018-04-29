### What is that?
- To execute everything you've added in.

### Example:

```js

const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client
jc.add('onJoin', { message: 'Welcome there, [user] have joined to our server', channel: 'channel-id', role: jc.getRole('New member', 'guild-id') } )
jc.exec( ); // Exec codes

client.login('token');
```