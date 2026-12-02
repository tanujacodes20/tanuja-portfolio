Hi, here's my Contract.dev assessment.

THREAD DRAFT (5 posts)

1/5
One Ethereum transaction. Four Aave V3 liquidations. Three of them repaid roughly 13 to 15 cents of stablecoin debt each. I found it while browsing Aave's Pool in Contract.dev. Tiny numbers, but a good look at how liquidation bots really work 🧵

2/5
I watched the Aave V3 Pool on Ethereum (0x87870Bca...A4E2) in Contract.dev and filtered events to LiquidationCall. The 7 day view listed 20. Four of them shared one tx hash, so I opened that one.

3/5
Tx 0x354b8e5d...a212c6, block 26396686, Nov 12 2026 05:11 UTC. One liquidator contract (0x8B28...bB95), four users, four asset pairs. Debt repaid: 0.1488 USDC, 0.0135 LINK, 0.131 GHO, 0.1307 USDT. Etherscan shows the same four logs.
https://etherscan.io/tx/0x354b8e5d69adc374d7d1f1f166bce88c5cb63440b7e9bce5796c45ac46a212c6

4/5
Etherscan also flags a reverted internal call, yet the tx succeeded. My guess, not verified: the bot tries many positions and tolerates failures. One tx is not a trend. For protocol teams: liquidations and reverts are public, so you can watch them live.

5/5
What helped in Contract.dev: paste the pool address, it spotted the proxy, decoded every event with token names, and let me filter to LiquidationCall and expand each field. Address to a specific tx took a few minutes.

LINKS
- Contract (Aave V3 Pool, Ethereum): https://etherscan.io/address/0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2
- Transaction: https://etherscan.io/tx/0x354b8e5d69adc374d7d1f1f166bce88c5cb63440b7e9bce5796c45ac46a212c6
- My Contract.dev workspace view (login required): https://app.contract.dev/contracts/1/0x87870bca3f3fd6335c3f4ce8392d69350b4fa4e2?view=activity
- Docs: https://docs.contract.dev

NOTE ON THE PRODUCT
- Most useful: automatic proxy detection, events decoded with token names, and the event filter with per-event counts. I went from an address to a specific transaction in a few minutes.
- Confusing: the Events view said "History from 12 Nov" while the 7D filter was selected, and I wasn't sure which one the counts followed. Tables, Metrics and Notifications only showed empty states pointing to the CLI.
- Missing or untested: I didn't try the CLI, so I couldn't test alerts, tables or metrics. My account showed the last 7 days of data.

I took about an hour.
