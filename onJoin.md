### When it works?

- When member join!

### Code Name:

``onJoin``

### Required arguments:

- **(String) channel:** `[ Channel ID ]` This channel will used for send the message below.

- **(String) message:** `[ Content ]` Greeting message.

### Optional arguments:

- **(String) role:** `[ Role ID ]` Add role to member who did join.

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


