### What is that?

- To define client to the package.

### Required arguments:

**( client ) client:** ``Client`` The client.


### Example:

```js

const Discord = require('discord.js');
const jc = require('jc-codes');
const client = new Discord.client();

jc.setClient( client ) // Put client

client.login('token');
```