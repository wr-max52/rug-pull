# RUG PULL — Blow Street '87

A one-button mock day-trading game in a single HTML file. 80s pixel-art trading terminal.

- Pick a bet (10 / 100 / 1,000 / 10,000 coins; you start with 1,000), then hit **START** to buy in. The $SNOW line moves up to ±20% every second for a 30-second trading day.
- Hit **SELL** to cash out. After that you watch what would have happened if you had held.
- The stock can crash any time after 1 second, and crashes are more likely in the first 10 seconds. If you're still holding when it crashes, you lose your stake.
- On 0.1% of days it goes to the moon (+1500%).

Open `index.html` in a browser. 1-4 = pick bet, Space = start/sell, M = mute.

Debug URL params: `?moon`, `?crash=5`, `?nocrash`.
