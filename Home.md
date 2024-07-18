Welcome to the vintage.js wiki!

quick start:
open console:
(powershell or cmd if you use windows)
```
npm install @master-harttmans/vintage.js dotenv
```

```js
const {
  Client
} = require("@master-harttmans/vintage.js");
const dotenv = require('dotenv').config();

const bot = new Client({
  token: `${process.env.token}`
});

bot.command("$Hello", "Hello, #author[username]");
bot.command("$say", "#message[1;]");
bot.start();
```

create `.env` file.
in `.env`:
token="YOUR_BOT_TOKEN"
