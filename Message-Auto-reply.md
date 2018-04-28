### What it does ?

- Replying to the member or send in same channel what did you wrote in arguments


### Code Number:

``1``

### Rquired arguments:

- **(String) message:** The message to check

- **(String) reply:** If there message found contains the message above, what'll it reply?

- **(Number) type:** Type of replying ( either replying with mention or not )

``1: With mention``
``2: Without mention``




### Example: 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client
jc.add(1, { message: 'ping', reply: 'Pong!', type: 1 }); 
// Result: when i write ping, it'll reply 'Pong!' with mention
jc.exec( ); // Exec codes

client.login('token');
```


