# Dynex Large Transactions

![Dynex Large Transactions: statistics, busiest addresses and the newest large transfers](assets/dynex-large-transactions-live-transactions-expanded.png)

Live: [logicencoder.com/dynex-large-transactions-monitor](https://logicencoder.com/dynex-large-transactions-monitor/)

Dynex Large Transactions is a WordPress plugin that shows the big transfers of DNX on one page. You see how much moved, when and between which addresses, and any address can be looked up. The transfers are found by the [Dynex Large Transactions Monitor](https://github.com/logicencoder/dynex-large-transactions-monitor-overview).

## Tech stack

| Layer | Technologies |
|---|---|
| Plugin | PHP, WordPress |
| Interface | HTML, CSS, JavaScript |
| Network | Dynex |

## Transaction feed

The newest transfers are on top, each with the date and time, block, transaction hash, direction and amount. New ones appear by themselves while the page is open, and older ones can be loaded below. A transfer can be opened for details, or the list can stay short so more of it fits on the screen.

![Dynex Large Transactions: the feed as a short list](assets/dynex-large-transactions-live-transactions-collapsed.png)

## Statistics

One transfer does not tell you much until you know what is usual. The statistics show the number of transactions in total, today and in the last 24 hours, 7 days and 30 days, how many come per hour and per day, the volume, the average transaction and the date of the oldest data. Under them are the active addresses, those that moved the most DNX and those with the most transactions.

The page shows what happened on the chain. It does not guess why.

![Dynex Large Transactions: totals, active addresses and the addresses with the highest volume](assets/dynex-large-transactions-live-statistics-panel.png)

## Address search

Put in a wallet address and you get only its transactions, with how many times it sent and received and how much DNX that was.

![Dynex Large Transactions: one address with its totals and its transactions](assets/dynex-large-transactions-live-address-search.png)

## WordPress administration

The same statistics, the largest transactions and the address search are in the WordPress administration too.

![Dynex Large Transactions in the WordPress administration: statistics, addresses and the largest transactions](assets/dynex-large-transactions-admin-dashboard.png)

## Settings

The dashboard is put on a page with a shortcode. The title, the number of transactions shown at first and how often the page looks for new ones can be changed, and the statistics and the search can be hidden.

![Dynex Large Transactions settings: number of transactions, refresh, title, statistics panel and address search](assets/dynex-large-transactions-admin-settings.png)

---

Private code: [dynex-large-transactions-plugin](https://github.com/logicencoder/dynex-large-transactions-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
