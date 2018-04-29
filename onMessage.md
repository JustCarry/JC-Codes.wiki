### When it works ?

- When it found message content contains your message content


### Code Name:

``onMessage``

### Required arguments:

- **(String) message:** `Content` The message to check

- **(String) reply:** `Content` The reply message.

**``Note: Use [user] to mention``**

### Optional arguments:

- **(String) addRole:** `Role ID` The role to add to member.

- **(String) removeRole:** `Role ID` The role to remove to member.

### Example: 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client
jc.add('onMessage', { message: 'ping', reply: '[user], Pong!' }); // Using onMessage code, example for ping pong,
jc.exec( ); // Exec codes

client.login('token');
```


