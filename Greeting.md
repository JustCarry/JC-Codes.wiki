### When it work?

- When member join!

### Code Number:

``1``

### Rquired arguments:

- **(String) channel:** Channel id ( This channel will used for send the message below )

- **(String) message:** Greeting message


### Example: 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client
jc.add(2, { channel: 'channel-id', message: 'Welcome [user]! We hope to enjoy with our server' }); // Using greeting code
// Result: When someone join, it'll send 'Welcome @someone! We hope to enjoy with our server' in channel what did you write

jc.exec( ); // Exec codes

client.login('token');
```


