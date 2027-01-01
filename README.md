# Last Laugh

An unofficial way to play Cards Against Humanity from your phones, for 3 to 20 people. Not made or endorsed by Cards Against Humanity.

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
- **The last round** is a haiku. Set it from the menu.

## The decks

- **Clean mix** (default): the Family Edition plus the main game without the sex and swearing.
- **Family Edition** on its own.
- **Uncensored:** the main game. Adults only.

## Changing the cards

All the cards are near the top of the script in `index.html`, one per line: `Q_MAIN` and `A_MAIN` for the main game, `Q_FAMILY` and `A_FAMILY` for the Family Edition. In the main lists, a line starting with `*` is only in the uncensored deck and one starting with `^` is only in the clean mix. You can also add your own from the setup screen without touching the code.

## How it works

The whole game is one static page with no server. Phones exchange encrypted messages through free public MQTT relays. Those relays come with no uptime promise, so the game uses four at once and needs only one.

QR codes are drawn with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT).

## Credit and license

The cards are by [Cards Against Humanity](https://www.cardsagainsthumanity.com), taken from their free print-at-home PDFs of the main game (versions 2.2 and 2.4) and the Family Edition. Changes: duplicates merged, line breaks removed, and some cards left out.

The main-game PDFs are licensed under [Creative Commons BY-NC-SA 2.0](https://creativecommons.org/licenses/by-nc-sa/2.0/), so this game is shared under the same license: give credit, never sell it, and share changes on the same terms. The Family Edition PDF carries no license text of its own.
