### When it works ?

- When it found message content contains your message content


### Code Name:

``onMessage``

### Required arguments:

- **(String) message:** `Content` The message to check

- **(String) reply:** `Content` If there message found contains the message above, what'll it reply?

``Note: Use [user] to mention``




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


