### What it does ?

- Replying to the member who did write "ping".

### What you can do ?

- You can add a custom reply!


### What is the code number ?

``1``

### What are the arguments ?

**client:** The client of discord!

**message:** Custom the message content to reply [ Optional ]


### Ex. 

```js
const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();
jc.use(1, {client: client, message: 'Pong!'}); // Using ping pong code

client.login('token');
```


