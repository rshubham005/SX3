# Updating the SX3 site at launch

Everything that changes at launch lives in `config.json`. No HTML edit is needed.
After saving `config.json`, upload it (or push) and hard-refresh the site. The page reads it on every load (`cache: no-store`).

If `config.json` is missing, broken or cannot be loaded (for example when `index.html` is opened from the disk), the site falls back to the pre-launch state: no contract address, every venue pending, whitepaper link `SX3Protocol-whitepaper.pdf`.

## Fields

| Field | Value | Effect |
| --- | --- | --- |
| `updatedAt` | `"2027-01-01"` | Date shown in the footer, written as "Site updated Jan 1, 2027". The copyright year updates by itself. |
| `phase` | `"prelaunch"` or `"live"` | `"live"` turns the hero status chip into "Live on Solana". Venues and buttons that are still pending then show "Coming soon" instead of the pre-launch dates. |
| `contractAddress` | `null` or the SX3 mint address | When set (valid Solana base58, 32-44 characters) the hero CA box and the CA bar in "Where to buy and track" show the address with a Copy CA button. The status chip also switches to "Live on Solana". |
| `whitepaper` | `"SX3Protocol-whitepaper.pdf"` or an `https://` URL | Every whitepaper button and link |
| `links.<key>` | `{ "status": "live", "url": "https://..." }` | Turns that venue into an active link. Both are required: `status` must be `"live"` and `url` must start with `https://`. Anything else keeps the pending state. |
| `updates` | list of `{ "date", "summary", "url" }` | Weekly Friday updates archive. `url` should be the X post. |

### Link keys

| Key | Where it appears |
| --- | --- |
| `pumpfun` | Where to buy (DEX), roadmap "Fair launch" status |
| `raydium` | Where to buy (DEX) |
| `grovex` | Where to buy (CEX), roadmap "GroveX" status |
| `ourbit` | Where to buy (CEX), roadmap "OurBit" status |
| `dexscreener`, `dextools`, `coinmarketcap`, `coingecko` | Track SX3 |
| `streamflow` | Track SX3 (Staking) and the "Stake SX3" button in Stake & Earn. The staking card status changes to "Live on Streamflow". |
| `lpLockProof` | "Liquidity lock proof" button under Tokenomics (Permanently locked liquidity) |
| `multisigProof` | "Configuration proof pending." in the risk rules (3x SOL equity pool section) becomes a "View configuration" link |

Every live market link is also listed in the footer under Markets.

## Launch day, 1 January 2027

```json
{
  "updatedAt": "2027-01-01",
  "phase": "live",
  "contractAddress": "PASTE_THE_REAL_MINT_ADDRESS",
  "links": {
    "pumpfun":    { "status": "live", "url": "https://pump.fun/coin/PASTE_THE_REAL_MINT_ADDRESS" },
    "grovex":     { "status": "live", "url": "https://VERIFIED_GROVEX_SX3_PAGE" },
    "streamflow": { "status": "live", "url": "https://VERIFIED_STREAMFLOW_STAKING_PAGE" },
    "dexscreener":{ "status": "live", "url": "https://dexscreener.com/solana/PASTE_PAIR_OR_MINT" }
  }
}
```

Keep the other keys as they are (`"status": "pending", "url": null`). Only switch a link on after opening the page and checking that it shows the real SX3 contract address.

## 4 January 2027 (OurBit) and later

Set `links.ourbit` to `{ "status": "live", "url": "https://VERIFIED_OURBIT_SX3_PAGE" }`. Add Raydium, DEXTools, CoinMarketCap, CoinGecko, the LP lock proof and the multisig proof the same way once each one exists and is verified.

## Weekly updates

Add one entry per Friday post, newest first:

```json
"updates": [
  { "date": "Jan 8, 2027", "summary": "Equity pool, fees and reserve update", "url": "https://x.com/SX3Protocol/status/..." }
]
```

## Never

- Never publish a contract address, market URL or staking URL that has not been verified.
- Never add APR numbers, balances or PnL by hand; they need a verified live source.
