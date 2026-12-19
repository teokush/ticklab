# TickLab

TickLab is an educational virtual strategy simulator. Market quotes and last-digit observations are streamed from Deriv's public WebSocket API; there is no random tick generator or fabricated price feed.

## Run locally
Open `index.html` in a modern browser with an internet connection. The browser connects to Deriv's public tick stream. If the connection is blocked by a network, no synthetic ticks are substituted.

## Publish with GitHub Pages
In this repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub will show the published URL on that page.

## Simulation boundary
The $1,000 balance, entries, payout assumptions, wins and losses are virtual calculations only. TickLab does not log into a Deriv account, use an API token, or purchase contracts. Historical ticks are used only to populate the digit distribution; the bot evaluates only new live ticks after you press **Start virtual bot**.
