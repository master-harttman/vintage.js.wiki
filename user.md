- interaction with user

---
`options` - required: `true`
`options?` - required: `false`
---

properties class `User`

``js
User {
  id: '1246481968627974204',
  bot: false,
  system: false,
  avatar: '262539f6d8a636f2ff77ccfb5be11d53',
  username: 'master_harttman',
  discriminator: '0',
  publicFlags: 128
}
```

use it in vintage

`$author[id]` == `<client>.author.id`: return id author.
`$author[username]` == `<client.author.username`: return display name.
and .etc