# Last Laugh

A dry, dark, never vulgar fill-in-the-blank card game for 3 to 20 people, played from your phones.

**Play:** https://ishaanbandekar.github.io/last-laugh-game/

1. One person opens the link, taps **Host a game** and picks the settings.
2. Everyone else scans the QR code and types a name. No app or account needed.
3. The host's phone shows a black card and reads it out loud. Everyone except the Card Czar plays a white card, or two for a Pick 2.
4. The host's phone flips and reads every answer, one by one. The Card Czar picks the winner, who gets a point. Then the next person is the Czar.
5. First to the winning score gets the last laugh.

The host's phone runs the game, so keep it on, plugged in and with the page open.

## House rules, all optional

- **Nobody is playing:** a fake player called Nobody plays a random card every round.
- **Bet a point** to play a second answer. The winner of the round takes it.
- **Trade a point** for ten new cards.
- **Everyone votes** instead of having a Card Czar.
- **Blank cards** let you write your own answer.
- **The last round** is a Pick 3. Set it from the menu.

## Changing the cards

All the cards are near the top of the script in `index.html`, one per line. `Q_DARK`, `Q_DARK2` (Pick 2) and `A_DARK` are the dark deck; `Q_SILLY` and `A_SILLY` are the kid-safe one. You can also add your own from the setup screen without touching the code. All cards are original.

## How it works

The whole game is one static page with no server. Phones exchange encrypted messages through free public MQTT relays. Those relays come with no uptime promise, so the game uses four at once and needs only one.

QR codes are drawn with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT).
