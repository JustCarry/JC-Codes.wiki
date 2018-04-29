### What is that?
- A way to get role quickly

### Required arguments:

**( String ) role:** ``Role name`` The role name, you don't need to write it fully. just write some of it.

**( String ) guild:** ``Guild ID`` The guild which have the role.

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