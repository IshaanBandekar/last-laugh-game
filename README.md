# Last Laugh

A party-safe, fill-in-the-blank card game for 3 to 20 people, played from your phones.

**Play:** https://ishaanbandekar.github.io/last-laugh-game/

1. One person opens the link, taps **Host a game** and picks the settings.
2. Everyone else scans the QR code and types a name. No app or account needed.
3. The host's phone shows each question and reads it out loud. Everyone picks an answer card on their own phone.
4. The host's phone reads every answer, one by one. Everyone votes, or a rotating judge decides, and the best answer wins the round.

The host's phone runs the game, so keep it on, plugged in and with the page open.

## Changing the cards

All the cards are near the top of the script in `index.html`, one per line: `Q_PARTY` and `Q_ANY` for questions (`____` is the blank) and `A_ALL` for answers. You can also add your own from the setup screen without touching the code.

## How it works

The whole game is one static page with no server. Phones exchange encrypted messages through free public MQTT relays. Those relays come with no uptime promise, so the game uses four at once and needs only one.

QR codes are drawn with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT).
