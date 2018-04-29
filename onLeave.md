### When it works ?

- When member leave!

### Code Name:

``onLeave``

### Required arguments:

- **(String) channel:** `Channel ID` This channel will used for send the message below.

- **(String) message:** `Content` Bye message.


### Example: 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client
jc.add('onLeave', { message: 'Bye, goodbye [user]', channel: '437170573982957568' });

jc.exec( ); // Exec codes

client.login('token');
```


