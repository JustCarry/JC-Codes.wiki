### What it does ?

- Replying to the member who did write "ping".

### What you can do ?

- You can add a custom reply!


### Code Number:

``1``

### Rquired arguments:

**client:** The client of discord!

### Optional arguments:

**message:** Custom message content to reply


### Example: 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();
jc.use(1, {client: client, message: 'Pong!'}); // Using ping pong code

client.login('token');
```


