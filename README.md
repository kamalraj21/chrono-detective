# Chrono Detective

A time-travel whodunit for 1 to 4 players. Each case takes place at three moments in time.

- **Case 1, The Lotus Seal:** a theft that spans 1350, 1920 and 2030.
- **Case 2, Murder at the Marigold:** one apartment block, one night, before, during and after a four-minute blackout. Read the residents' phones, and trust the parrot.

- **Solo:** tap *Investigate alone*.
- **Together:** tap *Play together*, open a case room, and let the others scan the QR code or type the 4-letter code. Each player takes one role.

Runs in any modern browser on phone, tablet or computer. No install.

## How multiplayer works
Players connect browser to browser (WebRTC). The first player hosts the room. [PeerJS](https://peerjs.com)'s public server only introduces the browsers to each other. Some mobile and office networks block direct links, so home Wi-Fi is the most reliable. If someone leaves the page, *Return to room* brings them back to the same case.

On phones and tablets the game aims for 30 frames a second and rests when nothing is happening. *More › ⚡* switches between Battery saver, Balanced and Smooth.

Ranks, badges and saves stay in each player's own browser.

## Credits
KayKit Adventurers by Kay Lousberg (CC0) · robot by Tomás Laulhé (CC0) · Poly Haven skies (CC0) · three.js and its example birds, horse and textures (MIT) · qrcode-generator by Kazuhiko Arase (MIT)
